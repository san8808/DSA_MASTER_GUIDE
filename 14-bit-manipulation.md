# 14 — Bit Manipulation

> Bit tricks turn `O(n)` work into `O(1)` and look like magic in interviews.
> The trick is recognizing patterns: **XOR** for cancellation, **AND** for extraction, **shifting** for power-of-2 math.

## Patterns Covered

1. [Bit Operators Cheatsheet (must memorize)](#1-bit-operators-cheatsheet)
2. [XOR Patterns (single number, missing number)](#2-xor-patterns)
3. [Bit Counting (Hamming weight)](#3-bit-counting)
4. [Power of 2 / Tricks with `n & (n-1)`](#4-power-of-2--n--n-1)
5. [Subset Generation via Bitmask](#5-subset-generation-via-bitmask)
6. [Bitmask DP](#6-bitmask-dp)
7. [Other Useful Tricks](#7-other-useful-tricks)

---

## 1. Bit Operators Cheatsheet

| Operator | Use |
|----------|-----|
| `&` (AND) | Mask / extract bits |
| `\|` (OR) | Set bits |
| `^` (XOR) | Toggle / find differences |
| `~`       | Bitwise NOT |
| `<< k`    | Multiply by `2^k` |
| `>> k`    | Divide by `2^k` (signed) |
| `>>> k`   | Divide by `2^k` (unsigned, fills with 0) |

### Essential one-liners (memorize them!)

```java
// Get the i-th bit (0 or 1)
int bit = (x >> i) & 1;

// Set the i-th bit to 1
x |= (1 << i);

// Clear the i-th bit (set to 0)
x &= ~(1 << i);

// Toggle the i-th bit
x ^= (1 << i);

// Check if x is power of 2
boolean isPow2 = x > 0 && (x & (x - 1)) == 0;

// Count set bits
int count = Integer.bitCount(x);

// Lowest set bit (a number with only the rightmost 1 of x)
int lowBit = x & -x;          // brilliant: -x is two's complement = ~x + 1

// Clear the lowest set bit
x = x & (x - 1);

// Number of bits to represent x
int width = 32 - Integer.numberOfLeadingZeros(x);
```

### XOR Properties (the heart of bit-DSA)

```
a ^ a = 0
a ^ 0 = a
a ^ b = b ^ a               (commutative)
(a ^ b) ^ c = a ^ (b ^ c)   (associative)
```

These four facts unlock most XOR-based tricks: **identical pairs cancel out, leaving the unique element**.

---

## 2. XOR Patterns

### 2.1 Single Number (every element appears twice except one)

```java
// LC 136 - Single Number: Find the only element appearing once when every other element appears twice
// Time: O(n) | Space: O(1)
public int singleNumber(int[] nums) {
    int x = 0;
    for (int n : nums) x ^= n;
    return x;
}
```

### 2.2 Single Number II (every element appears 3 times except one)

Track bits modulo 3 using two state variables.

```java
// LC 137 - Single Number II: Find the only element appearing once when every other element appears three times
// Time: O(n) | Space: O(1)
public int singleNumberII(int[] nums) {
    int ones = 0, twos = 0;
    for (int n : nums) {
        ones = (ones ^ n) & ~twos;
        twos = (twos ^ n) & ~ones;
    }
    return ones;
}
```

### 2.3 Single Number III (TWO numbers appear once, rest twice)

```java
// LC 260 - Single Number III: Find the two elements appearing exactly once when every other element appears twice
// Time: O(n) | Space: O(1)
public int[] singleNumberIII(int[] nums) {
    int xor = 0;
    for (int n : nums) xor ^= n;          // xor = a ^ b
    int diffBit = xor & -xor;             // a bit where a and b differ
    int a = 0, b = 0;
    for (int n : nums) {
        if ((n & diffBit) == 0) a ^= n;
        else                    b ^= n;
    }
    return new int[]{a, b};
}
```

**Mnemonic**: *"Find any bit that differs between the two unique elements. Use that bit to partition the array into two groups, each with exactly one unique element."*

### 2.4 Missing Number

```java
// LC 268 - Missing Number: Find the missing integer in an array containing n distinct numbers from 0..n
// Time: O(n) | Space: O(1)
public int missingNumber(int[] nums) {
    int xor = nums.length;
    for (int i = 0; i < nums.length; i++) xor ^= i ^ nums[i];
    return xor;
}
```

### Practice — XOR

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Single Number | Easy | Amazon, MSFT | [LC 136](https://leetcode.com/problems/single-number/) |
| 2 | Single Number II | Medium | Amazon | [LC 137](https://leetcode.com/problems/single-number-ii/) |
| 3 | Single Number III | Medium | FB | [LC 260](https://leetcode.com/problems/single-number-iii/) |
| 4 | Missing Number | Easy | Amazon, MSFT | [LC 268](https://leetcode.com/problems/missing-number/) |
| 5 | Find the Difference | Easy | Apple | [LC 389](https://leetcode.com/problems/find-the-difference/) |
| 6 | XOR Operation in an Array | Easy | — | [LC 1486](https://leetcode.com/problems/xor-operation-in-an-array/) |
| 7 | Sum of Two Integers (no `+` or `-`) | Medium | MSFT, Apple | [LC 371](https://leetcode.com/problems/sum-of-two-integers/) |

---

## 3. Bit Counting

### Hamming Weight (count 1-bits)

```java
// LC 191 - Number of 1 Bits (Hamming Weight): Count the number of set bits in an integer
// Time: O(k) where k = #set bits | Space: O(1)
public int hammingWeight(int n) {
    int count = 0;
    while (n != 0) {
        n &= (n - 1);   // clear lowest set bit
        count++;
    }
    return count;
}
// Or simply: Integer.bitCount(n)
```

**Why does `n & (n-1)` work?** Subtracting 1 flips all bits up to and including the lowest 1. AND-ing with `n` clears just that lowest 1.

### Counting Bits (LC 338) — DP

```java
// LC 338 - Counting Bits: For every i in 0..n, return the number of set bits in i
// Time: O(n) | Space: O(n) for the output array
public int[] countBits(int n) {
    int[] res = new int[n + 1];
    for (int i = 1; i <= n; i++) res[i] = res[i >> 1] + (i & 1);
    return res;
}
```

**Recurrence**: `bits(i) = bits(i / 2) + (i & 1)`. Beautiful.

### Hamming Distance

```java
// LC 461 - Hamming Distance: Count the positions at which the bits of two integers differ
// Time: O(1) for 32-bit ints | Space: O(1)
public int hammingDistance(int x, int y) {
    return Integer.bitCount(x ^ y);
}
```

### Practice — Bit Counting

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Number of 1 Bits | Easy | Apple | [LC 191](https://leetcode.com/problems/number-of-1-bits/) |
| 2 | Counting Bits | Easy | Amazon | [LC 338](https://leetcode.com/problems/counting-bits/) |
| 3 | Hamming Distance | Easy | FB | [LC 461](https://leetcode.com/problems/hamming-distance/) |
| 4 | Total Hamming Distance | Medium | FB | [LC 477](https://leetcode.com/problems/total-hamming-distance/) |
| 5 | Reverse Bits | Easy | Apple, Airbnb | [LC 190](https://leetcode.com/problems/reverse-bits/) |

---

## 4. Power of 2 / `n & (n-1)`

### Tricks

```java
// Is power of 2?
boolean isPowerOfTwo(int n) { return n > 0 && (n & (n - 1)) == 0; }

// Round up to next power of 2 (Java 11+ helper)
int nextPow2 = Integer.highestOneBit(n - 1) << 1;
```

### Power of Four (LC 342)

```java
// LC 342 - Power of Four: Determine whether a given integer is a power of four
// Time: O(1) | Space: O(1)
public boolean isPowerOfFour(int n) {
    return n > 0 && (n & (n - 1)) == 0 && (n & 0x55555555) != 0;
    //                                       ^ even-position bits = 1 in 0101...
}
```

### Practice — Power Tricks

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Power of Two | Easy | Apple | [LC 231](https://leetcode.com/problems/power-of-two/) |
| 2 | Power of Three | Easy | Apple | [LC 326](https://leetcode.com/problems/power-of-three/) |
| 3 | Power of Four | Easy | Apple | [LC 342](https://leetcode.com/problems/power-of-four/) |
| 4 | Bitwise AND of Numbers Range | Medium | FB | [LC 201](https://leetcode.com/problems/bitwise-and-of-numbers-range/) |

---

## 5. Subset Generation via Bitmask

### Concept

Every subset of `{0, 1, ..., n-1}` corresponds to a binary mask `0..(2^n - 1)`. Bit `i` set means "include element `i`".

```java
// LC 78 - Subsets: Generate every subset of a given integer array (via bitmask iteration)
// Time: O(n * 2^n) | Space: O(n * 2^n) for the output
public List<List<Integer>> subsets(int[] nums) {
    int n = nums.length;
    List<List<Integer>> res = new ArrayList<>();
    for (int mask = 0; mask < (1 << n); mask++) {
        List<Integer> subset = new ArrayList<>();
        for (int i = 0; i < n; i++)
            if ((mask & (1 << i)) != 0) subset.add(nums[i]);
        res.add(subset);
    }
    return res;
}
```

### Iterate over all submasks of a given mask `m`

```java
for (int s = m; s > 0; s = (s - 1) & m) {
    // s ranges over all NON-EMPTY submasks of m
}
```

This is a classic trick used in bitmask DP (e.g. sum over subsets).

### Practice — Subset Bitmask

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Subsets | Medium | Amazon | [LC 78](https://leetcode.com/problems/subsets/) |
| 2 | Maximum Length of a Concatenated String with Unique Characters | Medium | Google | [LC 1239](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/) |

---

## 6. Bitmask DP

### Concept

When `n ≤ ~20`, we can encode "which elements have I used so far" as a bitmask integer and DP over `(mask, ...)`.

### Travelling Salesman Problem (Held-Karp)

```java
// TSP (Held-Karp bitmask DP): Find the minimum cost Hamiltonian cycle visiting every city exactly once
// Time: O(2^n * n^2) | Space: O(2^n * n)
public int tsp(int[][] dist) {
    int n = dist.length;
    int[][] dp = new int[1 << n][n];
    for (int[] row : dp) Arrays.fill(row, Integer.MAX_VALUE / 2);
    dp[1][0] = 0;                                       // start at city 0
    for (int mask = 1; mask < (1 << n); mask++) {
        for (int u = 0; u < n; u++) {
            if ((mask & (1 << u)) == 0) continue;
            for (int v = 0; v < n; v++) {
                if ((mask & (1 << v)) != 0) continue;
                int next = mask | (1 << v);
                dp[next][v] = Math.min(dp[next][v], dp[mask][u] + dist[u][v]);
            }
        }
    }
    int best = Integer.MAX_VALUE;
    int full = (1 << n) - 1;
    for (int u = 1; u < n; u++) best = Math.min(best, dp[full][u] + dist[u][0]);
    return best;
}
```

`O(2^n × n²)`. Great for `n ≤ 20`.

### Practice — Bitmask DP

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Partition to K Equal Sum Subsets | Medium | Amazon | [LC 698](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/) |
| 2 | Maximum Students Taking Exam | Hard | Google | [LC 1349](https://leetcode.com/problems/maximum-students-taking-exam/) |
| 3 | Smallest Sufficient Team | Hard | Google | [LC 1125](https://leetcode.com/problems/smallest-sufficient-team/) |
| 4 | Beautiful Arrangement | Medium | Google | [LC 526](https://leetcode.com/problems/beautiful-arrangement/) |
| 5 | Travelling Salesman Problem | Hard | Foundational | — |

---

## 7. Other Useful Tricks

### Swap two integers without temp

```java
a ^= b; b ^= a; a ^= b;     // works because XOR is its own inverse
```

(Don't actually do this in production code, but interviewers love seeing it.)

### Add two integers without `+`

```java
// LC 371 - Sum of Two Integers: Return the sum of two integers without using + or -
// Time: O(1) for 32-bit ints | Space: O(1)
public int getSum(int a, int b) {
    while (b != 0) {
        int carry = (a & b) << 1;
        a = a ^ b;
        b = carry;
    }
    return a;
}
```

**Trick**: `a ^ b` = sum without carry, `(a & b) << 1` = the carry. Repeat until carry is zero.

### Detect if signs differ

```java
boolean diffSign = ((a ^ b) < 0);
```

### Multiply by 2, divide by 2

```java
int doubled = x << 1;
int halved  = x >> 1;
```

### Swap odd / even bits

```java
// LC 190 variant - Swap Odd/Even Bits: Swap every pair of adjacent bits (even position <-> odd position)
// Time: O(1) | Space: O(1)
int swapOddEven(int x) {
    return ((x & 0xAAAAAAAA) >>> 1) | ((x & 0x55555555) << 1);
}
```

---

## Topic Summary

```
"Find unique among pairs"           → XOR all of them
"Find missing in 0..n"              → XOR with indices and values
"Count set bits"                    → Integer.bitCount or n &= (n-1) trick
"Is power of 2 / 4"                 → (n & (n-1)) == 0
"Generate all subsets (small n)"    → Iterate masks 0..(2^n - 1)
"DP over which elements used"       → Bitmask DP (n ≤ 20)
"Find lowest set bit"               → n & -n
"No + allowed"                      → XOR for sum, AND<<1 for carry
```

**Top tip:** Bit problems often have very small `n` constraints (≤ 20 or ≤ 30). If you see a small `n` and the problem talks about subsets / states, **think bitmask immediately**.

---

> Next: [`15-sorting-algorithms.md`](./15-sorting-algorithms.md) — the foundation that makes greedy and binary search work.
