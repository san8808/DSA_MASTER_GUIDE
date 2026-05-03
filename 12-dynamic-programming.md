# 12 — Dynamic Programming (DP)

> The single most asked topic at top tech companies, and the one that makes most candidates panic.
> The cure is **patterns**. Once you recognize the pattern, the recurrence almost writes itself.

## Patterns Covered

1. [DP Foundations — How to Approach Any DP Problem](#1-dp-foundations)
2. [1-D DP: Climb / Rob / House / Decode](#2-1-d-dp)
3. [2-D Grid DP: Paths, Min Sum](#3-2-d-grid-dp)
4. [Knapsack 0/1](#4-knapsack-01)
5. [Unbounded Knapsack (Coin Change)](#5-unbounded-knapsack)
6. [LCS / Edit Distance / String DP](#6-lcs--edit-distance--string-dp)
7. [LIS — Longest Increasing Subsequence](#7-lis)
8. [Palindrome DP](#8-palindrome-dp)
9. [Matrix Chain / Interval / Partition DP](#9-interval-dp)
10. [State Machine DP (Stock problems)](#10-state-machine-dp)

---

## 1. DP Foundations

### The 5-step DP recipe

1. **Identify state** — what describes a subproblem? Usually 1–3 integers (`i`, `j`, `target`, ...).
2. **Define `dp[state]`** — what does it mean? *"Minimum cost to reach (i, j)"* etc.
3. **Write recurrence** — how does the current state combine with smaller states?
4. **Set base cases** — the smallest states that don't recurse.
5. **Decide order** — top-down (memoization) or bottom-up (tabulation).

### Top-down vs Bottom-up

| | Top-Down (memo) | Bottom-Up (tabulation) |
|--|------|------|
| Style | Recursion + cache | Iterative loops |
| Easier to write | ✅ | sometimes |
| Faster | (recursion overhead) | ✅ |
| Risk | Stack overflow on deep recursion | none |

> Start with top-down to **discover the recurrence**; convert to bottom-up if needed.

---

## 2. 1-D DP

### 2.1 Climbing Stairs (the "hello world" of DP)

```java
// LC 70 - Climbing Stairs: Count distinct ways to climb n stairs taking 1 or 2 steps at a time
// Time: O(n) | Space: O(1)
public int climbStairs(int n) {
    if (n <= 2) return n;
    int a = 1, b = 2;
    for (int i = 3; i <= n; i++) { int c = a + b; a = b; b = c; }
    return b;
}
```

**Recurrence**: `dp[i] = dp[i-1] + dp[i-2]` (Fibonacci).

### 2.2 House Robber

```java
// LC 198 - House Robber: Max money robbable from houses without robbing two adjacent ones
// Time: O(n) | Space: O(1)
public int rob(int[] nums) {
    int prev2 = 0, prev1 = 0;
    for (int n : nums) {
        int curr = Math.max(prev1, prev2 + n);
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

**Recurrence**: `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`.
*"Skip current and take prev OR rob current + dp two back."*

### 2.3 House Robber II (circular)

The first and last houses are adjacent. **Trick**: Run House Robber twice — once excluding the
first house, once excluding the last. Take max.

### 2.4 Decode Ways

```java
// LC 91 - Decode Ways: Count ways to decode a digit string into letters (A=1, ..., Z=26)
// Time: O(n) | Space: O(n)
public int numDecodings(String s) {
    int n = s.length();
    int[] dp = new int[n + 1];
    dp[0] = 1; dp[1] = s.charAt(0) == '0' ? 0 : 1;
    for (int i = 2; i <= n; i++) {
        int one = Integer.parseInt(s.substring(i - 1, i));
        int two = Integer.parseInt(s.substring(i - 2, i));
        if (one >= 1) dp[i] += dp[i - 1];
        if (two >= 10 && two <= 26) dp[i] += dp[i - 2];
    }
    return dp[n];
}
```

### Practice — 1-D DP

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Climbing Stairs | Easy | Amazon, Adobe | [LC 70](https://leetcode.com/problems/climbing-stairs/) |
| 2 | Min Cost Climbing Stairs | Easy | Amazon | [LC 746](https://leetcode.com/problems/min-cost-climbing-stairs/) |
| 3 | House Robber | Medium | Amazon, MSFT, JP Morgan | [LC 198](https://leetcode.com/problems/house-robber/) |
| 4 | House Robber II | Medium | Amazon, MSFT | [LC 213](https://leetcode.com/problems/house-robber-ii/) |
| 5 | Decode Ways | Medium | FB, Amazon | [LC 91](https://leetcode.com/problems/decode-ways/) |
| 6 | Word Break | Medium | Amazon, MSFT, FB | [LC 139](https://leetcode.com/problems/word-break/) |
| 7 | Maximum Subarray (Kadane) | Medium | Amazon, MSFT, JP Morgan | [LC 53](https://leetcode.com/problems/maximum-subarray/) |
| 8 | Maximum Product Subarray | Medium | LinkedIn | [LC 152](https://leetcode.com/problems/maximum-product-subarray/) |
| 9 | Jump Game | Medium | Amazon | [LC 55](https://leetcode.com/problems/jump-game/) |
| 10 | Jump Game II | Medium | Amazon | [LC 45](https://leetcode.com/problems/jump-game-ii/) |

---

## 3. 2-D Grid DP

### 3.1 Unique Paths

```java
// LC 62 - Unique Paths: Count paths in an m x n grid from top-left to bottom-right (moves: right/down)
// Time: O(m*n) | Space: O(m*n)
public int uniquePaths(int m, int n) {
    int[][] dp = new int[m][n];
    for (int i = 0; i < m; i++) dp[i][0] = 1;
    for (int j = 0; j < n; j++) dp[0][j] = 1;
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
    return dp[m - 1][n - 1];
}
```

### 3.2 Minimum Path Sum

```java
// LC 64 - Minimum Path Sum: Min-sum path in a grid from top-left to bottom-right (moves: right/down)
// Time: O(m*n) | Space: O(m*n)
public int minPathSum(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    int[][] dp = new int[m][n];
    dp[0][0] = grid[0][0];
    for (int i = 1; i < m; i++) dp[i][0] = dp[i - 1][0] + grid[i][0];
    for (int j = 1; j < n; j++) dp[0][j] = dp[0][j - 1] + grid[0][j];
    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[i][j] = Math.min(dp[i - 1][j], dp[i][j - 1]) + grid[i][j];
    return dp[m - 1][n - 1];
}
```

**Mnemonic**: For grid DP, think `dp[i][j]` = answer for the subgrid ending at `(i, j)`.
Recurrence usually depends on `(i-1,j)`, `(i,j-1)`, sometimes `(i-1,j-1)`.

### 3.3 Space-optimization to 1-D

When `dp[i][j]` only depends on `dp[i-1][*]` and `dp[i][*-1]`, you can keep just one row.

```java
// Minimum Path Sum (1-D space optimization): Roll dp over a single row to save memory
// Time: O(m*n) | Space: O(n)
public int minPathSumOpt(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    int[] dp = new int[n];
    dp[0] = grid[0][0];
    for (int j = 1; j < n; j++) dp[j] = dp[j - 1] + grid[0][j];
    for (int i = 1; i < m; i++) {
        dp[0] += grid[i][0];
        for (int j = 1; j < n; j++) dp[j] = Math.min(dp[j], dp[j - 1]) + grid[i][j];
    }
    return dp[n - 1];
}
```

### Practice — 2-D Grid DP

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Unique Paths | Medium | Amazon, MSFT | [LC 62](https://leetcode.com/problems/unique-paths/) |
| 2 | Unique Paths II (with obstacles) | Medium | Amazon | [LC 63](https://leetcode.com/problems/unique-paths-ii/) |
| 3 | Minimum Path Sum | Medium | Amazon | [LC 64](https://leetcode.com/problems/minimum-path-sum/) |
| 4 | Triangle | Medium | Amazon | [LC 120](https://leetcode.com/problems/triangle/) |
| 5 | Maximal Square | Medium | Apple, Amazon | [LC 221](https://leetcode.com/problems/maximal-square/) |
| 6 | Dungeon Game | Hard | MSFT | [LC 174](https://leetcode.com/problems/dungeon-game/) |
| 7 | Cherry Pickup | Hard | Amazon, Google | [LC 741](https://leetcode.com/problems/cherry-pickup/) |

---

## 4. Knapsack 0/1

### Concept

Given `n` items with weights and values, choose a subset to maximize value subject to capacity `W`.
**Each item used at most once**.

```java
// 0/1 Knapsack: Max value selecting items (each used at most once) with total weight <= W
// Time: O(n*W) | Space: O(n*W)
public int knapsack01(int[] wt, int[] val, int W) {
    int n = wt.length;
    int[][] dp = new int[n + 1][W + 1];
    for (int i = 1; i <= n; i++)
        for (int w = 0; w <= W; w++) {
            dp[i][w] = dp[i - 1][w];                                     // skip item
            if (wt[i - 1] <= w)
                dp[i][w] = Math.max(dp[i][w], dp[i - 1][w - wt[i - 1]] + val[i - 1]);
        }
    return dp[n][W];
}
```

### 1-D space-optimized (iterate `w` from right to left)

```java
// 0/1 Knapsack (1-D space-optimized): Iterate weights right-to-left to reuse a single dp row
// Time: O(n*W) | Space: O(W)
public int knapsack01Opt(int[] wt, int[] val, int W) {
    int[] dp = new int[W + 1];
    for (int i = 0; i < wt.length; i++)
        for (int w = W; w >= wt[i]; w--)
            dp[w] = Math.max(dp[w], dp[w - wt[i]] + val[i]);
    return dp[W];
}
```

**Why right-to-left?** So you don't accidentally use the same item twice in this iteration.

### Variants

- **Subset Sum** (LC 416): partition into two equal-sum subsets. `dp[w]` = "can we make sum w?".
- **Target Sum** (LC 494): assign +/− to each → reduces to subset sum.

```java
// LC 416 - Partition Equal Subset Sum: Check if array can be split into two subsets with equal sums
// Time: O(n*sum) | Space: O(sum)
public boolean canPartition(int[] nums) {
    int sum = Arrays.stream(nums).sum();
    if (sum % 2 != 0) return false;
    int target = sum / 2;
    boolean[] dp = new boolean[target + 1];
    dp[0] = true;
    for (int n : nums)
        for (int w = target; w >= n; w--)
            dp[w] = dp[w] || dp[w - n];
    return dp[target];
}
```

### Practice — Knapsack 0/1

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Partition Equal Subset Sum | Medium | Amazon, FB | [LC 416](https://leetcode.com/problems/partition-equal-subset-sum/) |
| 2 | Target Sum | Medium | FB, Amazon | [LC 494](https://leetcode.com/problems/target-sum/) |
| 3 | Last Stone Weight II | Medium | FB | [LC 1049](https://leetcode.com/problems/last-stone-weight-ii/) |
| 4 | Ones and Zeroes | Medium | Amazon | [LC 474](https://leetcode.com/problems/ones-and-zeroes/) |
| 5 | Profitable Schemes | Hard | Google | [LC 879](https://leetcode.com/problems/profitable-schemes/) |

---

## 5. Unbounded Knapsack

Same but each item can be used **any number of times**. Iterate `w` **left-to-right**.

```java
// LC 322 - Coin Change: Find the minimum number of coins to make a given amount (-1 if impossible)
// Time: O(amount * coins.length) | Space: O(amount)
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);             // sentinel
    dp[0] = 0;
    for (int c : coins)
        for (int w = c; w <= amount; w++)
            dp[w] = Math.min(dp[w], dp[w - c] + 1);
    return dp[amount] > amount ? -1 : dp[amount];
}
```

```java
// LC 518 - Coin Change II: Count the number of coin combinations that sum to the target amount
// Time: O(amount * coins.length) | Space: O(amount)
public int change(int amount, int[] coins) {
    int[] dp = new int[amount + 1];
    dp[0] = 1;
    for (int c : coins)
        for (int w = c; w <= amount; w++)
            dp[w] += dp[w - c];
    return dp[amount];
}
```

**Rule of thumb**:
- **Outer = items, inner = weight** → counts **combinations** (ignores order).
- **Outer = weight, inner = items** → counts **permutations** (order matters).

### Practice — Unbounded Knapsack

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Coin Change | Medium | Amazon, MSFT, JP Morgan | [LC 322](https://leetcode.com/problems/coin-change/) |
| 2 | Coin Change II | Medium | Amazon | [LC 518](https://leetcode.com/problems/coin-change-ii/) |
| 3 | Combination Sum IV (permutations!) | Medium | Google | [LC 377](https://leetcode.com/problems/combination-sum-iv/) |
| 4 | Perfect Squares | Medium | Google | [LC 279](https://leetcode.com/problems/perfect-squares/) |
| 5 | Integer Break | Medium | Google | [LC 343](https://leetcode.com/problems/integer-break/) |

---

## 6. LCS / Edit Distance / String DP

### 6.1 Longest Common Subsequence (LCS)

```java
// LC 1143 - Longest Common Subsequence: Length of the longest subsequence common to two strings
// Time: O(m*n) | Space: O(m*n)
public int longestCommonSubsequence(String a, String b) {
    int m = a.length(), n = b.length();
    int[][] dp = new int[m + 1][n + 1];
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++) {
            if (a.charAt(i - 1) == b.charAt(j - 1)) dp[i][j] = dp[i - 1][j - 1] + 1;
            else dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
        }
    return dp[m][n];
}
```

**Recurrence**: If chars match, take diagonal +1. Else take max of (skip char of `a`, skip char of `b`).

### 6.2 Edit Distance

```java
// LC 72 - Edit Distance: Min insert/delete/replace operations to transform w1 into w2
// Time: O(m*n) | Space: O(m*n)
public int minDistance(String w1, String w2) {
    int m = w1.length(), n = w2.length();
    int[][] dp = new int[m + 1][n + 1];
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++) {
            if (w1.charAt(i - 1) == w2.charAt(j - 1)) dp[i][j] = dp[i - 1][j - 1];
            else dp[i][j] = 1 + Math.min(dp[i - 1][j - 1],   // replace
                                Math.min(dp[i - 1][j],       // delete
                                         dp[i][j - 1]));     // insert
        }
    return dp[m][n];
}
```

**Mnemonic for edit distance**: *"Diagonal = replace, Up = delete, Left = insert."*

### 6.3 Distinct Subsequences (LC 115)

`dp[i][j]` = number of subsequences of `s[0..i-1]` equaling `t[0..j-1]`.

### Practice — String DP

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Longest Common Subsequence | Medium | Amazon, MSFT | [LC 1143](https://leetcode.com/problems/longest-common-subsequence/) |
| 2 | Edit Distance | Hard | Amazon, MSFT, Google | [LC 72](https://leetcode.com/problems/edit-distance/) |
| 3 | Distinct Subsequences | Hard | MSFT | [LC 115](https://leetcode.com/problems/distinct-subsequences/) |
| 4 | Wildcard Matching | Hard | FB, MSFT | [LC 44](https://leetcode.com/problems/wildcard-matching/) |
| 5 | Regular Expression Matching | Hard | Google | [LC 10](https://leetcode.com/problems/regular-expression-matching/) |
| 6 | Longest Common Substring | Medium | Foundational | [GFG](https://www.geeksforgeeks.org/longest-common-substring-dp-29/) |
| 7 | Interleaving String | Medium | Bloomberg | [LC 97](https://leetcode.com/problems/interleaving-string/) |
| 8 | Word Break II | Hard | Google, Amazon | [LC 140](https://leetcode.com/problems/word-break-ii/) |

---

## 7. LIS

### 7.1 O(n²) DP

```java
// LC 300 - Longest Increasing Subsequence: Length of the longest strictly increasing subsequence
// Time: O(n^2) | Space: O(n)
public int lengthOfLIS(int[] nums) {
    int n = nums.length;
    int[] dp = new int[n];
    Arrays.fill(dp, 1);
    int best = 1;
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++)
            if (nums[j] < nums[i]) dp[i] = Math.max(dp[i], dp[j] + 1);
        best = Math.max(best, dp[i]);
    }
    return best;
}
```

### 7.2 O(n log n) Patience Sort

```java
// LC 300 - Longest Increasing Subsequence (patience sort): Length of longest strictly increasing subseq
// Time: O(n log n) | Space: O(n)
public int lengthOfLISFast(int[] nums) {
    List<Integer> tails = new ArrayList<>();
    for (int x : nums) {
        int lo = 0, hi = tails.size();
        while (lo < hi) {
            int mid = (lo + hi) / 2;
            if (tails.get(mid) < x) lo = mid + 1; else hi = mid;
        }
        if (lo == tails.size()) tails.add(x);
        else tails.set(lo, x);
    }
    return tails.size();
}
```

**Mnemonic**: *"Maintain piles of cards; for each new card, place it on the leftmost pile where it fits.
The number of piles = LIS length."* (`tails[i]` = smallest possible tail of an LIS of length `i+1`.)

### Practice — LIS

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Longest Increasing Subsequence | Medium | Amazon, MSFT | [LC 300](https://leetcode.com/problems/longest-increasing-subsequence/) |
| 2 | Number of Longest Increasing Subsequences | Medium | FB | [LC 673](https://leetcode.com/problems/number-of-longest-increasing-subsequence/) |
| 3 | Russian Doll Envelopes | Hard | Google | [LC 354](https://leetcode.com/problems/russian-doll-envelopes/) |
| 4 | Longest String Chain | Medium | Amazon, Google | [LC 1048](https://leetcode.com/problems/longest-string-chain/) |
| 5 | Maximum Length of Pair Chain | Medium | Google | [LC 646](https://leetcode.com/problems/maximum-length-of-pair-chain/) |

---

## 8. Palindrome DP

### Longest Palindromic Subsequence

```java
// LC 516 - Longest Palindromic Subsequence: Length of the longest subsequence of s that is a palindrome
// Time: O(n^2) | Space: O(n^2)
public int longestPalindromeSubseq(String s) {
    int n = s.length();
    int[][] dp = new int[n][n];
    for (int i = 0; i < n; i++) dp[i][i] = 1;
    for (int len = 2; len <= n; len++)
        for (int i = 0; i + len - 1 < n; i++) {
            int j = i + len - 1;
            if (s.charAt(i) == s.charAt(j)) dp[i][j] = dp[i + 1][j - 1] + 2;
            else dp[i][j] = Math.max(dp[i + 1][j], dp[i][j - 1]);
        }
    return dp[0][n - 1];
}
```

### Palindrome Partitioning II (min cuts)

```java
// LC 132 - Palindrome Partitioning II: Minimum cuts so every substring of the partition is a palindrome
// Time: O(n^2) | Space: O(n^2)
public int minCut(String s) {
    int n = s.length();
    boolean[][] pal = new boolean[n][n];
    for (int i = 0; i < n; i++) pal[i][i] = true;
    for (int len = 2; len <= n; len++)
        for (int i = 0; i + len - 1 < n; i++) {
            int j = i + len - 1;
            if (s.charAt(i) == s.charAt(j) && (len == 2 || pal[i + 1][j - 1])) pal[i][j] = true;
        }
    int[] dp = new int[n];
    for (int i = 0; i < n; i++) {
        if (pal[0][i]) { dp[i] = 0; continue; }
        dp[i] = i;
        for (int j = 1; j <= i; j++)
            if (pal[j][i]) dp[i] = Math.min(dp[i], dp[j - 1] + 1);
    }
    return dp[n - 1];
}
```

### Practice — Palindrome DP

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Longest Palindromic Substring | Medium | Amazon, MSFT | [LC 5](https://leetcode.com/problems/longest-palindromic-substring/) |
| 2 | Longest Palindromic Subsequence | Medium | Amazon | [LC 516](https://leetcode.com/problems/longest-palindromic-subsequence/) |
| 3 | Palindrome Partitioning II | Hard | Amazon | [LC 132](https://leetcode.com/problems/palindrome-partitioning-ii/) |
| 4 | Count Different Palindromic Subsequences | Hard | Google | [LC 730](https://leetcode.com/problems/count-different-palindromic-subsequences/) |
| 5 | Valid Palindrome III (k deletions) | Hard | FB | [LC 1216](https://leetcode.com/problems/valid-palindrome-iii/) |

---

## 9. Interval DP

### Concept

`dp[i][j]` = best/cost for the subproblem on the **interval** `[i, j]`. Iterate by increasing length.

### Matrix Chain Multiplication

```java
// Matrix Chain Multiplication: Min scalar multiplications to multiply a chain of matrices (interval DP)
// Time: O(n^3) | Space: O(n^2)
public int matrixChainOrder(int[] dims) {
    int n = dims.length - 1;
    int[][] dp = new int[n][n];
    for (int len = 2; len <= n; len++)
        for (int i = 0; i + len - 1 < n; i++) {
            int j = i + len - 1;
            dp[i][j] = Integer.MAX_VALUE;
            for (int k = i; k < j; k++)
                dp[i][j] = Math.min(dp[i][j],
                    dp[i][k] + dp[k + 1][j] + dims[i] * dims[k + 1] * dims[j + 1]);
        }
    return dp[0][n - 1];
}
```

### Burst Balloons

```java
// LC 312 - Burst Balloons: Max coins by bursting balloons in optimal order (classic interval DP)
// Time: O(n^3) | Space: O(n^2)
public int maxCoins(int[] nums) {
    int n = nums.length;
    int[] a = new int[n + 2];
    a[0] = a[n + 1] = 1;
    for (int i = 0; i < n; i++) a[i + 1] = nums[i];
    int[][] dp = new int[n + 2][n + 2];
    for (int len = 1; len <= n; len++)
        for (int l = 1; l + len - 1 <= n; l++) {
            int r = l + len - 1;
            for (int k = l; k <= r; k++)
                dp[l][r] = Math.max(dp[l][r],
                    dp[l][k - 1] + a[l - 1] * a[k] * a[r + 1] + dp[k + 1][r]);
        }
    return dp[1][n];
}
```

**Mnemonic**: *"For interval DP, choose the **last** thing done (e.g., last balloon burst, last
multiplication), recurse on the two halves."*

### Practice — Interval DP

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Burst Balloons | Hard | Google, Amazon | [LC 312](https://leetcode.com/problems/burst-balloons/) |
| 2 | Stone Game | Medium | FB | [LC 877](https://leetcode.com/problems/stone-game/) |
| 3 | Stone Game II / III / V | Med/Hard | LeetCode | [LC 1140](https://leetcode.com/problems/stone-game-ii/) |
| 4 | Remove Boxes | Hard | Tencent | [LC 546](https://leetcode.com/problems/remove-boxes/) |
| 5 | Predict the Winner | Medium | Google | [LC 486](https://leetcode.com/problems/predict-the-winner/) |
| 6 | Strange Printer | Hard | Google | [LC 664](https://leetcode.com/problems/strange-printer/) |

---

## 10. State Machine DP (Stock Problems)

The "Best Time to Buy and Sell Stock" series is the canonical state-machine DP family.

```java
// LC 121 - Best Time to Buy and Sell Stock: Max profit from at most one buy-then-sell transaction
// Time: O(n) | Space: O(1)
public int maxProfit(int[] prices) {
    int minP = Integer.MAX_VALUE, profit = 0;
    for (int p : prices) {
        minP = Math.min(minP, p);
        profit = Math.max(profit, p - minP);
    }
    return profit;
}
```

```java
// LC 122 - Best Time to Buy and Sell Stock II: Max profit with unlimited non-overlapping transactions
// Time: O(n) | Space: O(1)
public int maxProfitII(int[] prices) {
    int profit = 0;
    for (int i = 1; i < prices.length; i++)
        if (prices[i] > prices[i - 1]) profit += prices[i] - prices[i - 1];
    return profit;
}
```

```java
// LC 309 - Best Time to Buy and Sell Stock with Cooldown: Unlimited txns with 1-day cooldown after sell
// Time: O(n) | Space: O(1)
public int maxProfitCooldown(int[] prices) {
    int hold = Integer.MIN_VALUE, sold = 0, rest = 0;
    for (int p : prices) {
        int prevSold = sold;
        sold = hold + p;
        hold = Math.max(hold, rest - p);
        rest = Math.max(rest, prevSold);
    }
    return Math.max(sold, rest);
}
```

```java
// LC 188 - Best Time to Buy and Sell Stock IV: Max profit with at most k transactions
// Time: O(n*k) | Space: O(k)
public int maxProfitK(int k, int[] prices) {
    int n = prices.length;
    if (n == 0 || k == 0) return 0;
    if (k >= n / 2) {
        int profit = 0;
        for (int i = 1; i < n; i++) if (prices[i] > prices[i-1]) profit += prices[i] - prices[i-1];
        return profit;
    }
    int[] buy = new int[k + 1], sell = new int[k + 1];
    Arrays.fill(buy, Integer.MIN_VALUE);
    for (int p : prices)
        for (int j = 1; j <= k; j++) {
            buy[j]  = Math.max(buy[j],  sell[j - 1] - p);
            sell[j] = Math.max(sell[j], buy[j] + p);
        }
    return sell[k];
}
```

**Mnemonic**: For each day, you're in one of these states: `holding`, `cash` (after sell), `rest`.
DP over `(day, transactions used, state)`.

### Practice — State Machine / Stocks

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Best Time to Buy and Sell Stock | Easy | Amazon, MSFT, JP Morgan | [LC 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) |
| 2 | Best Time to Buy and Sell Stock II | Medium | Amazon, MSFT, Bloomberg | [LC 122](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) |
| 3 | Best Time to Buy and Sell Stock III | Hard | Bloomberg | [LC 123](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) |
| 4 | Best Time to Buy and Sell Stock IV | Hard | Citadel | [LC 188](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/) |
| 5 | With Cooldown | Medium | Bloomberg | [LC 309](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) |
| 6 | With Transaction Fee | Medium | Bloomberg | [LC 714](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/) |

---

## Topic Summary

```
"Count ways / Min cost / Max profit"               → DP candidate
"Choose a subset summing to X"                     → Knapsack 0/1
"Make change with unlimited coins"                 → Unbounded Knapsack
"Compare/transform 2 strings"                      → 2-D String DP (LCS / Edit Distance)
"Longest increasing ___"                           → LIS (n² or n log n)
"Palindrome related"                               → Length-by-length 2-D DP, expand from middle
"Game / partition / matrix chain"                  → Interval DP (decide LAST move)
"Buy/sell with state"                              → State-machine DP
"DAG of overlapping subproblems"                   → Memoize (top-down) → tabulate (bottom-up)
```

**Top tips:**
- If you can articulate `dp[state]` in a single English sentence, you're ~80% done.
- Always **draw the recursion tree** for small inputs to spot overlapping subproblems.
- Space optimization (1D rolling) is a *common follow-up question*. Practice both versions.
- For 2-D string DP, indexing trick: `dp[i+1][j+1]` corresponds to chars `a[i]` and `b[j]` —
  saves you boundary checks.

---

> Next: [`13-greedy.md`](./13-greedy.md) — when a local optimum is the global optimum.
