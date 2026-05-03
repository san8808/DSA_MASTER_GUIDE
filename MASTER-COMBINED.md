# DSA Master Guide (Java) — Combined

> One single file for offline reading or PDF export. Open `README.md` for navigation.

---

# DSA Master Guide (Java) — Pattern-Wise

A complete, pattern-wise Data Structures & Algorithms guide tailored for cracking
**JP Morgan, Microsoft, Amazon, Salesforce, Google, Meta** and other top tech companies.

> Source structure inspired by the [DSA Patterns mind map by CodeWithNishchal](https://whimsical.com/dsa-patterns-47DQdVg8MiLZ1idPyveWFr).
> All code examples are written in **Java 17+**.

---

## How to Use This Guide

Each topic file is structured the same way so you build muscle memory:

```
TOPIC
 └── PATTERN
      ├── Concept (what / when / why)
      ├── Java code template (clean, runnable)
      ├── Variations (sub-patterns / edge cases)
      ├── Mnemonic / Trick to remember
      ├── Time & Space complexity
      └── LeetCode practice list (with company tags)
```

**Recommended workflow per pattern:**

1. Read the *Concept* + *Mnemonic*. Don't skip — patterns are recognized by keywords.
2. Type the Java template **by hand** (don't copy-paste). Muscle memory matters.
3. Solve 2 easy + 2 medium problems using the template before moving on.
4. Revisit the pattern after 3 days, then 7 days (spaced repetition).

---

## Table of Contents (16 Topics)

| # | Topic | Patterns | Difficulty | When you typically need it |
|---|-------|---------:|-----------|----------------------------|
| 01 | [Arrays](./01-arrays.md) | 10+ | ⭐⭐ | Almost every problem |
| 02 | [Strings](./02-strings.md) | 4 | ⭐⭐ | Parsing, validation, palindromes |
| 03 | [Hash Map](./03-hashmap.md) | 5 | ⭐ | "frequency", "anagram", "pair" |
| 04 | [Stack](./04-stack.md) | 6 | ⭐⭐ | "next greater", "valid parens", "histogram" |
| 05 | [Queue / Deque](./05-queue-deque.md) | 4 | ⭐⭐ | BFS, sliding window max |
| 06 | [Linked List](./06-linked-list.md) | 3 | ⭐⭐ | Cycle, reverse, merge |
| 07 | [Trees](./07-trees.md) | 7 | ⭐⭐⭐ | Hierarchical data |
| 08 | [Recursion](./08-recursion.md) | 6 | ⭐⭐⭐ | "all combinations", "all paths" |
| 09 | [Heap](./09-heap.md) | 5 | ⭐⭐ | "top K", "K largest/smallest", "median" |
| 10 | [Graphs](./10-graphs.md) | 9 | ⭐⭐⭐⭐ | Network, dependencies, shortest path |
| 11 | [Trie](./11-trie.md) | 4 | ⭐⭐ | "prefix", "autocomplete", "dictionary" |
| 12 | [Dynamic Programming](./12-dynamic-programming.md) | 9 | ⭐⭐⭐⭐⭐ | "min/max", "count ways", "longest" |
| 13 | [Greedy](./13-greedy.md) | 6 | ⭐⭐⭐ | "interval", "scheduling", "minimum cost" |
| 14 | [Bit Manipulation](./14-bit-manipulation.md) | 6 | ⭐⭐ | "single number", "power of 2", "subsets" |
| 15 | [Sorting Algorithms](./15-sorting-algorithms.md) | 9 | ⭐⭐ | Foundations |
| 16 | [Range Structures](./16-range-structures.md) | 4 | ⭐⭐⭐⭐ | "range query", "range update" |

> A single concatenated file is also available: [`MASTER-COMBINED.md`](./MASTER-COMBINED.md) — convert it to PDF if you want one printable document.

---

## The 80/20 Rule (start here)

If you only have a few weeks, master these **6 patterns first** — they unlock 80% of interview questions:

1. **Two Pointers** (Arrays, Strings, Linked List)
2. **Sliding Window** (Arrays, Strings)
3. **HashMap** (Frequency, Lookup)
4. **Binary Search** (sorted data, "answer the question" pattern)
5. **DFS / BFS** (Trees + Graphs)
6. **Dynamic Programming** (1D + 2D + Knapsack)

---

## Pattern Recognition Cheat Sheet

When you read a problem, scan for **keywords** and immediately think of the pattern:

| If you see...                                              | Think...                                  |
|------------------------------------------------------------|-------------------------------------------|
| "sorted array", "find pair with sum"                       | **Two Pointers (opposite direction)**     |
| "longest/shortest substring/subarray", "at most K distinct"| **Sliding Window**                        |
| "subarray sum equals K", "range sum query"                 | **Prefix Sum / HashMap**                  |
| "find in sorted", "minimize/maximize value such that..."   | **Binary Search (on answer)**             |
| "frequency of", "anagram", "duplicate"                     | **HashMap**                               |
| "next greater/smaller element", "histogram"                | **Monotonic Stack**                       |
| "sliding window maximum/minimum"                           | **Monotonic Deque**                       |
| "level order", "shortest path in unweighted graph"         | **BFS**                                   |
| "all paths", "connected components", "explore"             | **DFS**                                   |
| "course prerequisites", "build order"                      | **Topological Sort**                      |
| "is connected", "merge groups", "redundant edge"           | **Union Find**                            |
| "shortest path with weights ≥ 0"                           | **Dijkstra**                              |
| "shortest path with negative weights"                      | **Bellman-Ford**                          |
| "k largest / k smallest"                                   | **Heap (size K)**                         |
| "median of stream"                                         | **Two Heaps**                             |
| "merge K sorted ___"                                       | **Min Heap of size K**                    |
| "max/min with constraints", "count ways to..."             | **Dynamic Programming**                   |
| "generate all permutations / combinations / subsets"       | **Backtracking**                          |
| "longest common ___", "edit distance"                      | **2D DP**                                 |
| "buy low sell high", "interval merging"                    | **Greedy / Sort first**                   |
| "single number", "swap without temp"                       | **Bit Manipulation (XOR)**                |
| "prefix matching", "autocomplete"                          | **Trie**                                  |
| "range sum / range update / point query"                   | **Segment Tree / Fenwick BIT**            |
| "detect cycle in linked list"                              | **Fast & Slow Pointers**                  |
| "1..n with one missing/duplicate"                          | **Cyclic Sort**                           |
| "palindrome"                                               | **Two Pointers** or **Expand Around Center** |

Print this table. Tape it next to your monitor.

---

## 8-Week Study Plan (≈ 2 hours/day)

| Week | Topics | Goal |
|------|--------|------|
| 1 | Arrays (Two Pointers, Sliding Window) + Strings | 14 problems |
| 2 | HashMap + Stack + Queue/Deque | 14 problems |
| 3 | Linked List + Recursion (intro) | 12 problems |
| 4 | Trees (Traversal, DFS, BFS, BST) | 14 problems |
| 5 | Heap + Trie + Bit Manipulation | 12 problems |
| 6 | Graphs (DFS/BFS, Topological Sort, Union Find, Dijkstra) | 12 problems |
| 7 | Dynamic Programming (1D, 2D, Knapsack, LCS, LIS) | 14 problems |
| 8 | Greedy + Sorting + Range Structures + 3 Mock Interviews | 14 problems + mocks |

**Total ≈ 100 high-quality problems**, which is enough to clear most rounds at JP Morgan, Microsoft, Amazon, Salesforce.

---

## Java Setup Tips

- **JDK**: 17 LTS or 21 LTS (`sdk install java 21.0.4-tem`)
- **IDE**: IntelliJ IDEA Community
- **Useful imports** (memorize these — type them without thinking):

```java
import java.util.*;            // List, Map, Set, ArrayList, HashMap, HashSet, ArrayDeque, PriorityQueue, LinkedList, Arrays, Collections, Comparator
import java.util.stream.*;     // Streams (rarely in interview, but handy)
```

- **Classes you'll use 90% of the time**:
  - `ArrayList<>`, `HashMap<>`, `HashSet<>`
  - `ArrayDeque<>` (use it for both **Stack** and **Queue** — faster than `Stack` and `LinkedList`)
  - `PriorityQueue<>` (min-heap by default; pass `Comparator.reverseOrder()` for max-heap)
  - `int[]` over `Integer[]` whenever possible (heap of `int[]` for pairs is the cleanest pattern)

- **Performance gotcha**: Java's `Stack` class is legacy and synchronized. **Always prefer `ArrayDeque`**:
  ```java
  Deque<Integer> stack = new ArrayDeque<>();
  stack.push(1); stack.pop(); stack.peek();
  ```

---

## Companies Covered

Each pattern lists problems tagged with these companies (based on community-reported interview frequency):

- 🟠 **Amazon** — Loves Trees, Graphs, DP, Two Pointers
- 🔵 **Microsoft** — Strings, Linked List, Trees, DP
- 🟡 **JP Morgan** — Arrays, HashMap, Strings, OOP-heavy
- 🟢 **Salesforce** — Arrays, Strings, Trees, simple DP
- 🔴 **Google** — Heavy on Graphs, DP, Tries
- 🟣 **Meta** — Trees, Graphs, BFS, DP

---

## Final Tips for Interview Day

1. **Restate the problem** in your own words — clears 30% of misunderstandings.
2. **Walk through 1 example** before coding — interviewers love this.
3. **State the brute force** first, then optimize. Don't jump to the optimal solution silently.
4. **Talk while you code** — narrate your decisions.
5. **Test with edge cases**: empty, single element, duplicates, negative, overflow.
6. **Ask about constraints**: input size? values range? sorted? distinct?
7. **Behavioral matters at JPMC/MSFT** — prep STAR stories alongside DSA.

Good luck — now open [`01-arrays.md`](./01-arrays.md) and start. 🚀


---

# 01 — Arrays

> Arrays are the **most common** topic in coding interviews. Master these patterns and you've handled
> ~30% of all questions you'll ever see at JP Morgan, Microsoft, Amazon, Salesforce, Google, Meta.

## Patterns Covered

1. [Two Pointers](#1-two-pointers)
   - 1.1 Opposite Direction (converging)
   - 1.2 Same Direction (fast & slow)
   - 1.3 Partition / Dutch National Flag
2. [Sliding Window](#2-sliding-window)
   - 2.1 Fixed Size Window
   - 2.2 Variable Size Window
3. [Prefix Sum](#3-prefix-sum)
   - 3.1 1-D Prefix Sum
   - 3.2 Prefix Sum + HashMap (subarray sum = K)
   - 3.3 2-D Prefix Sum
4. [Kadane's Algorithm](#4-kadanes-algorithm)
5. [Cyclic Sort](#5-cyclic-sort)
6. [Binary Search on Arrays](#6-binary-search-on-arrays)
7. [Merge Intervals](#7-merge-intervals)
8. [In-place Rotation / Reversal](#8-in-place-rotation--reversal)
9. [Matrix Patterns](#9-matrix-patterns)
10. [Subarray Tricks (Boyer-Moore, etc.)](#10-subarray-tricks)

---

## 1. Two Pointers

### Concept

Use **two indices** that move through the array (often, but not always, from opposite ends).
The trick is that the pointers' movement is *guided by the data*, not by nested loops, which lets you
avoid the `O(n²)` brute force and get to `O(n)`.

**When to use:**
- Array (or string) is **sorted** → opposite-direction pointers
- Need to find a **pair / triplet** with a property
- Need to **partition** elements (separate evens/odds, 0s/1s/2s, etc.)
- Need to **modify in place** (remove duplicates, move zeros)

### 1.1 Opposite Direction (Converging)

The pointers start at the two ends and move toward each other.

**Mnemonic**: *"Sorted + pair = two pointers from ends"*

```java
// LC 167 - Two Sum II: Find 1-indexed positions of two numbers in a sorted array that sum to target
// Time: O(n) | Space: O(1)
public int[] twoSum(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left < right) {
        int sum = nums[left] + nums[right];
        if (sum == target) return new int[]{left + 1, right + 1};
        else if (sum < target) left++;   // need bigger sum
        else right--;                     // need smaller sum
    }
    return new int[]{-1, -1};
}
```

**Why does this work?** Because the array is sorted, if the current sum is too small, moving `left`
right is the only move that can grow it. Symmetrically for too-big.

#### Sub-pattern: 3Sum / 4Sum
Sort first, then fix one (or two) elements and use two pointers on the remaining range.

```java
// LC 15 - 3Sum: Return all unique triplets in the array that sum to zero
// Time: O(n^2) | Space: O(1) extra (excluding output)
public List<List<Integer>> threeSum(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> res = new ArrayList<>();
    for (int i = 0; i < nums.length - 2; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue;          // skip dup for fixed
        int l = i + 1, r = nums.length - 1, target = -nums[i];
        while (l < r) {
            int sum = nums[l] + nums[r];
            if (sum == target) {
                res.add(Arrays.asList(nums[i], nums[l], nums[r]));
                while (l < r && nums[l] == nums[l + 1]) l++;    // skip dup left
                while (l < r && nums[r] == nums[r - 1]) r--;    // skip dup right
                l++; r--;
            } else if (sum < target) l++;
            else r--;
        }
    }
    return res;
}
```

### 1.2 Same Direction (Fast & Slow)

Both pointers start at the beginning. The **slow pointer** marks the boundary of the "good" prefix,
the **fast pointer** scans forward.

**Mnemonic**: *"In-place modification → slow keeps the answer, fast explores"*

```java
// LC 26 - Remove Duplicates from Sorted Array: Remove duplicates in-place and return new length
// Time: O(n) | Space: O(1)
public int removeDuplicates(int[] nums) {
    if (nums.length == 0) return 0;
    int slow = 0;
    for (int fast = 1; fast < nums.length; fast++) {
        if (nums[fast] != nums[slow]) {
            slow++;
            nums[slow] = nums[fast];
        }
    }
    return slow + 1;        // length of unique prefix
}
```

```java
// LC 283 - Move Zeroes: Move all zeros to the end while preserving order of non-zero elements
// Time: O(n) | Space: O(1)
public void moveZeroes(int[] nums) {
    int slow = 0;
    for (int fast = 0; fast < nums.length; fast++) {
        if (nums[fast] != 0) {
            int tmp = nums[slow]; nums[slow] = nums[fast]; nums[fast] = tmp;
            slow++;
        }
    }
}
```

### 1.3 Partition / Dutch National Flag

Three pointers (`low`, `mid`, `high`) carve the array into 3 regions in **one pass, O(n) time and O(1) space**.

**Use case:** Sort an array of 0s, 1s, 2s. Or partition by some key (negatives left, positives right).

```java
// LC 75 - Sort Colors: Sort array of 0s, 1s, 2s in-place using the Dutch National Flag partition
// Time: O(n) | Space: O(1)
public void sortColors(int[] nums) {
    int low = 0, mid = 0, high = nums.length - 1;
    while (mid <= high) {
        if (nums[mid] == 0) {
            swap(nums, low++, mid++);
        } else if (nums[mid] == 1) {
            mid++;
        } else { // nums[mid] == 2
            swap(nums, mid, high--);
            // do NOT mid++ — the swapped-in value is unknown
        }
    }
}
private void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }
```

**Trick to remember**: Imagine three buckets (`< pivot`, `= pivot`, `> pivot`). `low` is the right
edge of bucket-1, `high` is the left edge of bucket-3, `mid` is the explorer.

### Complexity (Two Pointers)

| Sub-pattern | Time | Space |
|-------------|:----:|:-----:|
| Opposite Direction | O(n) | O(1) |
| Same Direction | O(n) | O(1) |
| Dutch Flag | O(n) | O(1) |
| 3Sum (with sort) | O(n²) | O(1) extra |

### Practice — Two Pointers

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Two Sum II — Input Array is Sorted | Easy | Amazon, Apple | [LC 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) |
| 2 | Valid Palindrome | Easy | Microsoft, FB | [LC 125](https://leetcode.com/problems/valid-palindrome/) |
| 3 | Remove Duplicates from Sorted Array | Easy | Amazon, MSFT, JP Morgan | [LC 26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) |
| 4 | Move Zeroes | Easy | Amazon, FB, Salesforce | [LC 283](https://leetcode.com/problems/move-zeroes/) |
| 5 | Container With Most Water | Medium | Amazon, MSFT, Bloomberg | [LC 11](https://leetcode.com/problems/container-with-most-water/) |
| 6 | 3Sum | Medium | Amazon, Adobe, Apple | [LC 15](https://leetcode.com/problems/3sum/) |
| 7 | 3Sum Closest | Medium | Bloomberg, Amazon | [LC 16](https://leetcode.com/problems/3sum-closest/) |
| 8 | Sort Colors (Dutch Flag) | Medium | Microsoft, Amazon, FB | [LC 75](https://leetcode.com/problems/sort-colors/) |
| 9 | Trapping Rain Water | Hard | Amazon, MSFT, Goldman | [LC 42](https://leetcode.com/problems/trapping-rain-water/) |
| 10 | 4Sum | Medium | Amazon, Adobe | [LC 18](https://leetcode.com/problems/4sum/) |

---

## 2. Sliding Window

### Concept

A "window" is a contiguous range `[left, right]` over the array. You **slide** it to compute results
for all windows in `O(n)` total time instead of `O(n·k)`.

**When to use:**
- Problem mentions **contiguous subarray / substring**
- Asks for **max / min / count / longest / shortest** with some constraint
- A brute-force "try every window" would be `O(n²)`

### 2.1 Fixed-Size Window

The window length `k` is given. Slide it across, maintaining the running sum / count.

**Template:**
```java
// Fixed-Size Sliding Window template: Maximum sum of any contiguous subarray of length k
// Time: O(n) | Space: O(1)
public int maxSumFixedWindow(int[] nums, int k) {
    int sum = 0;
    for (int i = 0; i < k; i++) sum += nums[i];   // first window
    int max = sum;
    for (int i = k; i < nums.length; i++) {
        sum += nums[i] - nums[i - k];             // add new, remove old
        max = Math.max(max, sum);
    }
    return max;
}
```

### 2.2 Variable-Size Window

Window grows by moving `right`, shrinks by moving `left` while a constraint is violated.

**Template ("longest with constraint"):**
```java
// Variable-Size Sliding Window template: Longest subarray satisfying some problem-specific constraint
// Time: O(n) | Space: O(k) for the window-state map
public int longestWithConstraint(int[] nums) {
    int left = 0, best = 0;
    Map<Integer, Integer> state = new HashMap<>();   // window state

    for (int right = 0; right < nums.length; right++) {
        // 1) include nums[right]
        state.merge(nums[right], 1, Integer::sum);

        // 2) shrink while constraint violated
        while (constraintViolated(state)) {
            state.merge(nums[left], -1, Integer::sum);
            if (state.get(nums[left]) == 0) state.remove(nums[left]);
            left++;
        }

        // 3) update answer
        best = Math.max(best, right - left + 1);
    }
    return best;
}
private boolean constraintViolated(Map<Integer,Integer> s) { /* problem-specific */ return false; }
```

**Concrete example — Longest Substring Without Repeating Characters:**
```java
// LC 3 - Longest Substring Without Repeating Characters: Length of the longest substring with all distinct chars
// Time: O(n) | Space: O(1) (fixed 128-entry ASCII counter)
public int lengthOfLongestSubstring(String s) {
    int[] count = new int[128];     // ASCII
    int left = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        count[c]++;
        while (count[c] > 1) {       // duplicate detected
            count[s.charAt(left)]--;
            left++;
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**Trick to remember**: For *longest* problems → window grows greedily, shrinks **only when** invalid.
For *shortest* problems → window grows until valid, then shrinks while still valid (and updates min each step).

```java
// LC 209 - Minimum Size Subarray Sum: Length of the shortest contiguous subarray with sum >= target
// Time: O(n) | Space: O(1)
public int minSubArrayLen(int target, int[] nums) {
    int left = 0, sum = 0, best = Integer.MAX_VALUE;
    for (int right = 0; right < nums.length; right++) {
        sum += nums[right];
        while (sum >= target) {
            best = Math.min(best, right - left + 1);
            sum -= nums[left++];
        }
    }
    return best == Integer.MAX_VALUE ? 0 : best;
}
```

### Complexity (Sliding Window)

| Operation | Time | Space |
|-----------|:----:|:-----:|
| Standard window | O(n) | O(k) for state |

> Each element enters and leaves the window at most once → amortized `O(1)` per step.

### Practice — Sliding Window

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Maximum Average Subarray I | Easy | Facebook | [LC 643](https://leetcode.com/problems/maximum-average-subarray-i/) |
| 2 | Longest Substring Without Repeating Characters | Medium | Amazon, MSFT, Bloomberg | [LC 3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) |
| 3 | Minimum Size Subarray Sum | Medium | Amazon, JP Morgan | [LC 209](https://leetcode.com/problems/minimum-size-subarray-sum/) |
| 4 | Permutation in String | Medium | Microsoft, Amazon | [LC 567](https://leetcode.com/problems/permutation-in-string/) |
| 5 | Find All Anagrams in a String | Medium | Amazon, Uber | [LC 438](https://leetcode.com/problems/find-all-anagrams-in-a-string/) |
| 6 | Longest Repeating Character Replacement | Medium | Google, Amazon | [LC 424](https://leetcode.com/problems/longest-repeating-character-replacement/) |
| 7 | Fruit Into Baskets | Medium | Google, Amazon | [LC 904](https://leetcode.com/problems/fruit-into-baskets/) |
| 8 | Minimum Window Substring | Hard | Amazon, MSFT, FB, Salesforce | [LC 76](https://leetcode.com/problems/minimum-window-substring/) |
| 9 | Sliding Window Maximum | Hard | Amazon, Google | [LC 239](https://leetcode.com/problems/sliding-window-maximum/) |
| 10 | Subarrays with K Different Integers | Hard | FB, Amazon | [LC 992](https://leetcode.com/problems/subarrays-with-k-different-integers/) |

---

## 3. Prefix Sum

### Concept

Pre-compute `prefix[i] = nums[0] + nums[1] + ... + nums[i-1]`.
Then any range sum `nums[i..j]` is `prefix[j+1] - prefix[i]` in **O(1)**.

**When to use:**
- Many range-sum queries
- Need to find subarrays with a specific sum
- 2-D submatrix sum queries

### 3.1 1-D Prefix Sum

```java
// LC 303 - Range Sum Query Immutable: Precompute prefix sums to answer range-sum queries in O(1)
// Time: O(n) build, O(1) per query | Space: O(n)
class NumArray {
    private final int[] prefix;
    public NumArray(int[] nums) {
        prefix = new int[nums.length + 1];
        for (int i = 0; i < nums.length; i++) prefix[i + 1] = prefix[i] + nums[i];
    }
    public int sumRange(int left, int right) {
        return prefix[right + 1] - prefix[left];
    }
}
```

### 3.2 Prefix Sum + HashMap (THE most asked subarray pattern)

**Subarray Sum Equals K (LC 560)** — count subarrays whose sum is exactly `k`.

```java
// LC 560 - Subarray Sum Equals K: Count contiguous subarrays whose sum equals k
// Time: O(n) | Space: O(n)
public int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> prefixCount = new HashMap<>();
    prefixCount.put(0, 1);                   // empty prefix
    int sum = 0, count = 0;
    for (int n : nums) {
        sum += n;
        // we want a previous prefix `sum - k`
        count += prefixCount.getOrDefault(sum - k, 0);
        prefixCount.merge(sum, 1, Integer::sum);
    }
    return count;
}
```

**Mnemonic**: *"prefix[j] - prefix[i] = K → for each j, look up (prefix[j] - K) in the map"*

This pattern unlocks: subarray sum = K, divisible by K, equal 0s and 1s, contiguous array, etc.

### 3.3 2-D Prefix Sum

```java
// LC 304 - Range Sum Query 2D Immutable: Precompute 2-D prefix sums to answer submatrix-sum queries in O(1)
// Time: O(r*c) build, O(1) per query | Space: O(r*c)
class NumMatrix {
    private final int[][] pre;
    public NumMatrix(int[][] m) {
        int r = m.length, c = m[0].length;
        pre = new int[r + 1][c + 1];
        for (int i = 1; i <= r; i++)
            for (int j = 1; j <= c; j++)
                pre[i][j] = m[i-1][j-1] + pre[i-1][j] + pre[i][j-1] - pre[i-1][j-1];
    }
    public int sumRegion(int r1, int c1, int r2, int c2) {
        return pre[r2+1][c2+1] - pre[r1][c2+1] - pre[r2+1][c1] + pre[r1][c1];
    }
}
```

**Visualize**: It's "inclusion-exclusion" — add big rectangle, subtract two strips, add back the corner.

### Practice — Prefix Sum

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Range Sum Query — Immutable | Easy | Bloomberg | [LC 303](https://leetcode.com/problems/range-sum-query-immutable/) |
| 2 | Running Sum of 1d Array | Easy | Amazon | [LC 1480](https://leetcode.com/problems/running-sum-of-1d-array/) |
| 3 | Subarray Sum Equals K | Medium | Amazon, FB, Salesforce | [LC 560](https://leetcode.com/problems/subarray-sum-equals-k/) |
| 4 | Continuous Subarray Sum (multiple of K) | Medium | FB, Amazon, JP Morgan | [LC 523](https://leetcode.com/problems/continuous-subarray-sum/) |
| 5 | Contiguous Array (equal 0s and 1s) | Medium | FB, Amazon | [LC 525](https://leetcode.com/problems/contiguous-array/) |
| 6 | Range Sum Query 2D — Immutable | Medium | MSFT, Bloomberg | [LC 304](https://leetcode.com/problems/range-sum-query-2d-immutable/) |
| 7 | Maximum Size Subarray Sum Equals k | Medium | FB | [LC 325](https://leetcode.com/problems/maximum-size-subarray-sum-equals-k/) |
| 8 | Product of Array Except Self | Medium | Amazon, MSFT, Apple | [LC 238](https://leetcode.com/problems/product-of-array-except-self/) |
| 9 | Number of Subarrays with Bounded Maximum | Medium | Apple | [LC 795](https://leetcode.com/problems/number-of-subarrays-with-bounded-maximum/) |

---

## 4. Kadane's Algorithm

### Concept

The optimal answer to "**maximum sum contiguous subarray**" can be computed by deciding, at each
index, whether to **extend** the previous subarray or **start a new one** with just the current
element.

```java
// LC 53 - Maximum Subarray: Maximum sum of any contiguous subarray (Kadane's algorithm)
// Time: O(n) | Space: O(1)
public int maxSubArray(int[] nums) {
    int curr = nums[0], best = nums[0];
    for (int i = 1; i < nums.length; i++) {
        curr = Math.max(nums[i], curr + nums[i]);   // extend or restart
        best = Math.max(best, curr);
    }
    return best;
}
```

**Trick to remember**: *"At every step, ask 'is my baggage helping me or hurting me?' If hurting,
drop it (start fresh)."*

### Variants

- **Maximum Product Subarray** (LC 152): track both `max` and `min` (because a negative × negative = positive).
- **Maximum Circular Subarray Sum** (LC 918): `max(kadane, total - minKadane)`.

### Practice — Kadane

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Maximum Subarray | Medium | Amazon, MSFT, Apple, JP Morgan | [LC 53](https://leetcode.com/problems/maximum-subarray/) |
| 2 | Maximum Product Subarray | Medium | LinkedIn, Amazon | [LC 152](https://leetcode.com/problems/maximum-product-subarray/) |
| 3 | Maximum Sum Circular Subarray | Medium | FB, Goldman | [LC 918](https://leetcode.com/problems/maximum-sum-circular-subarray/) |
| 4 | Best Time to Buy and Sell Stock | Easy | Amazon, MSFT, JP Morgan | [LC 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) |
| 5 | Maximum Absolute Sum of Any Subarray | Medium | Google | [LC 1749](https://leetcode.com/problems/maximum-absolute-sum-of-any-subarray/) |
| 6 | K-Concatenation Maximum Sum | Medium | Amazon | [LC 1191](https://leetcode.com/problems/k-concatenation-maximum-sum/) |

---

## 5. Cyclic Sort

### Concept

If the array contains numbers in a known range like `[1..n]` or `[0..n-1]`, you can place each
number at its correct index in **O(n) time and O(1) space**.

```java
// Cyclic Sort helper: Place each value 1..n at index value-1 by repeated swaps
// Time: O(n) | Space: O(1)
public void cyclicSort(int[] nums) {        // numbers are 1..n
    int i = 0;
    while (i < nums.length) {
        int correct = nums[i] - 1;          // 0-based correct index
        if (nums[i] != nums[correct]) {
            int t = nums[i]; nums[i] = nums[correct]; nums[correct] = t;
        } else {
            i++;
        }
    }
}
```

**After sorting, finding missing/duplicate is trivial:**

```java
// LC 448 - Find All Numbers Disappeared in an Array: Return values in [1..n] missing from nums (also covers LC 268, LC 287 patterns)
// Time: O(n) | Space: O(1) extra (excluding output)
public List<Integer> findDisappearedNumbers(int[] nums) {
    cyclicSort(nums);
    List<Integer> res = new ArrayList<>();
    for (int i = 0; i < nums.length; i++)
        if (nums[i] != i + 1) res.add(i + 1);
    return res;
}
```

**Mnemonic**: *"Range is `1..n` → cyclic sort. Each number has a home."*

### Practice — Cyclic Sort

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Missing Number | Easy | Amazon, MSFT | [LC 268](https://leetcode.com/problems/missing-number/) |
| 2 | Find All Numbers Disappeared in an Array | Easy | Google, Amazon | [LC 448](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/) |
| 3 | Find the Duplicate Number | Medium | Amazon, MSFT | [LC 287](https://leetcode.com/problems/find-the-duplicate-number/) |
| 4 | Find All Duplicates in an Array | Medium | Amazon | [LC 442](https://leetcode.com/problems/find-all-duplicates-in-an-array/) |
| 5 | First Missing Positive | Hard | Amazon, MSFT, Stripe | [LC 41](https://leetcode.com/problems/first-missing-positive/) |
| 6 | Set Mismatch | Easy | Amazon | [LC 645](https://leetcode.com/problems/set-mismatch/) |

---

## 6. Binary Search on Arrays

> Full Binary Search treatment is in the Sorting chapter, but **binary search on the answer** is so
> common in array problems that it lives here too.

### 6.1 Classic Binary Search

```java
// LC 704 - Binary Search: Find target index in a sorted array, or -1 if absent
// Time: O(log n) | Space: O(1)
public int search(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;        // avoid overflow
        if (nums[mid] == target) return mid;
        if (nums[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
```

### 6.2 Lower / Upper Bound (find boundaries)

```java
// Lower Bound helper: First index i in a sorted array such that nums[i] >= target
// Time: O(log n) | Space: O(1)
public int lowerBound(int[] nums, int target) {
    int lo = 0, hi = nums.length;          // [lo, hi)
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}
```

### 6.3 Binary Search on Answer

When the answer space is monotonic, search **on the answer**, not on the array.
*"Can we achieve X? If yes, try smaller (or bigger). If no, try the other direction."*

```java
// LC 875 - Koko Eating Bananas: Minimum integer eating speed k that finishes all piles within h hours
// Time: O(n log m) where m = max(piles) | Space: O(1)
public int minEatingSpeed(int[] piles, int h) {
    int lo = 1, hi = Arrays.stream(piles).max().getAsInt();
    while (lo < hi) {
        int k = lo + (hi - lo) / 2;
        if (canEatAll(piles, h, k)) hi = k;     // try slower
        else lo = k + 1;                          // need faster
    }
    return lo;
}
private boolean canEatAll(int[] piles, int h, int k) {
    long hours = 0;
    for (int p : piles) hours += (p + k - 1) / k;
    return hours <= h;
}
```

### Practice — Binary Search

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Binary Search | Easy | Amazon | [LC 704](https://leetcode.com/problems/binary-search/) |
| 2 | Search Insert Position | Easy | Amazon, Apple | [LC 35](https://leetcode.com/problems/search-insert-position/) |
| 3 | First Bad Version | Easy | FB, Google | [LC 278](https://leetcode.com/problems/first-bad-version/) |
| 4 | Find First and Last Position of Element in Sorted Array | Medium | LinkedIn, FB | [LC 34](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) |
| 5 | Search in Rotated Sorted Array | Medium | Amazon, MSFT, JP Morgan | [LC 33](https://leetcode.com/problems/search-in-rotated-sorted-array/) |
| 6 | Find Minimum in Rotated Sorted Array | Medium | Amazon, MSFT | [LC 153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) |
| 7 | Koko Eating Bananas | Medium | Google, FB | [LC 875](https://leetcode.com/problems/koko-eating-bananas/) |
| 8 | Capacity To Ship Packages Within D Days | Medium | Amazon, Google | [LC 1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) |
| 9 | Median of Two Sorted Arrays | Hard | Amazon, Google, Apple | [LC 4](https://leetcode.com/problems/median-of-two-sorted-arrays/) |
| 10 | Split Array Largest Sum | Hard | FB, Google | [LC 410](https://leetcode.com/problems/split-array-largest-sum/) |

---

## 7. Merge Intervals

### Concept

Sort intervals by start time, then sweep:
- If current interval **overlaps** with the last merged → extend the end.
- Else → push current as a new interval.

```java
// LC 56 - Merge Intervals: Merge all overlapping intervals after sorting by start
// Time: O(n log n) | Space: O(n) for the output list
public int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
    List<int[]> merged = new ArrayList<>();
    for (int[] cur : intervals) {
        if (!merged.isEmpty() && cur[0] <= merged.get(merged.size() - 1)[1]) {
            merged.get(merged.size() - 1)[1] = Math.max(merged.get(merged.size() - 1)[1], cur[1]);
        } else {
            merged.add(cur);
        }
    }
    return merged.toArray(new int[0][]);
}
```

**Trick**: 99% of interval problems start with `Arrays.sort(intervals, (a,b) -> a[0]-b[0])`.

### Variants
- **Insert Interval (LC 57)**: 3-phase merge — before, overlap, after.
- **Meeting Rooms II (LC 253)**: count max simultaneous → use min-heap of end times, OR sweep line.
- **Non-overlapping Intervals (LC 435)**: greedy by **end time**.

### Practice — Intervals

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Merge Intervals | Medium | Amazon, FB, MSFT, JP Morgan | [LC 56](https://leetcode.com/problems/merge-intervals/) |
| 2 | Insert Interval | Medium | Google, LinkedIn | [LC 57](https://leetcode.com/problems/insert-interval/) |
| 3 | Non-overlapping Intervals | Medium | FB, Salesforce | [LC 435](https://leetcode.com/problems/non-overlapping-intervals/) |
| 4 | Meeting Rooms | Easy | FB, Amazon | [LC 252](https://leetcode.com/problems/meeting-rooms/) |
| 5 | Meeting Rooms II | Medium | FB, Amazon, MSFT | [LC 253](https://leetcode.com/problems/meeting-rooms-ii/) |
| 6 | Interval List Intersections | Medium | FB, Amazon | [LC 986](https://leetcode.com/problems/interval-list-intersections/) |
| 7 | Minimum Number of Arrows to Burst Balloons | Medium | Salesforce | [LC 452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) |
| 8 | Car Pooling | Medium | Amazon | [LC 1094](https://leetcode.com/problems/car-pooling/) |

---

## 8. In-place Rotation / Reversal

### Concept

Rotating an array by `k` positions can be done in `O(n)` time and `O(1)` space using the
**three-reverse trick**:

```java
// LC 189 - Rotate Array: Rotate the array right by k steps in-place using the three-reverse trick
// Time: O(n) | Space: O(1)
public void rotate(int[] nums, int k) {
    int n = nums.length;
    k %= n;
    reverse(nums, 0, n - 1);     // reverse whole
    reverse(nums, 0, k - 1);     // reverse first k
    reverse(nums, k, n - 1);     // reverse the rest
}
private void reverse(int[] a, int i, int j) {
    while (i < j) { int t = a[i]; a[i++] = a[j]; a[j--] = t; }
}
```

**Visualize:** `[1,2,3,4,5,6,7]`, k=3 → reverse all → `[7,6,5,4,3,2,1]` → reverse first 3 → `[5,6,7,4,3,2,1]` → reverse rest → `[5,6,7,1,2,3,4]`.

### Practice — Rotation/Reversal

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Rotate Array | Medium | MSFT, Amazon | [LC 189](https://leetcode.com/problems/rotate-array/) |
| 2 | Reverse String | Easy | Amazon, Apple | [LC 344](https://leetcode.com/problems/reverse-string/) |
| 3 | Rotate Image (Matrix) | Medium | MSFT, Amazon, Apple | [LC 48](https://leetcode.com/problems/rotate-image/) |
| 4 | Reverse Words in a String | Medium | MSFT, Apple | [LC 151](https://leetcode.com/problems/reverse-words-in-a-string/) |

---

## 9. Matrix Patterns

Matrices are 2-D arrays. The same patterns apply, but think in `(row, col)`.

### 9.1 Spiral Traversal

```java
// LC 54 - Spiral Matrix: Return all elements of the matrix in spiral order
// Time: O(r*c) | Space: O(1) extra (excluding output)
public List<Integer> spiralOrder(int[][] m) {
    List<Integer> res = new ArrayList<>();
    int top = 0, bot = m.length - 1, left = 0, right = m[0].length - 1;
    while (top <= bot && left <= right) {
        for (int c = left; c <= right; c++) res.add(m[top][c]);
        top++;
        for (int r = top; r <= bot; r++) res.add(m[r][right]);
        right--;
        if (top <= bot) {
            for (int c = right; c >= left; c--) res.add(m[bot][c]);
            bot--;
        }
        if (left <= right) {
            for (int r = bot; r >= top; r--) res.add(m[r][left]);
            left++;
        }
    }
    return res;
}
```

### 9.2 Rotate 90° In Place

```java
// LC 48 - Rotate Image: Rotate an n x n matrix by 90 degrees clockwise in-place via transpose + row reverse
// Time: O(n^2) | Space: O(1)
public void rotate(int[][] m) {
    int n = m.length;
    // 1. transpose
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++) {
            int t = m[i][j]; m[i][j] = m[j][i]; m[j][i] = t;
        }
    // 2. reverse each row
    for (int[] row : m) {
        for (int l = 0, r = n - 1; l < r; l++, r--) {
            int t = row[l]; row[l] = row[r]; row[r] = t;
        }
    }
}
```

### 9.3 Search a 2-D Matrix (Staircase Search)

If rows are sorted left→right and columns top→bottom (LC 240), start at the **top-right** corner
and either go left (current too big) or down (current too small).

```java
// LC 240 - Search a 2D Matrix II: Search a target in a matrix sorted by rows and columns using staircase walk from top-right
// Time: O(r + c) | Space: O(1)
public boolean searchMatrix(int[][] m, int target) {
    int r = 0, c = m[0].length - 1;
    while (r < m.length && c >= 0) {
        if (m[r][c] == target) return true;
        if (m[r][c] > target) c--;
        else r++;
    }
    return false;
}
```

### 9.4 Set Matrix Zeroes (in place)

Use the first row & first column themselves as markers (LC 73). `O(1)` extra space.

### Practice — Matrix

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Spiral Matrix | Medium | Amazon, MSFT, JP Morgan | [LC 54](https://leetcode.com/problems/spiral-matrix/) |
| 2 | Rotate Image | Medium | Amazon, MSFT | [LC 48](https://leetcode.com/problems/rotate-image/) |
| 3 | Set Matrix Zeroes | Medium | Amazon, MSFT, Salesforce | [LC 73](https://leetcode.com/problems/set-matrix-zeroes/) |
| 4 | Search a 2D Matrix | Medium | Amazon | [LC 74](https://leetcode.com/problems/search-a-2d-matrix/) |
| 5 | Search a 2D Matrix II | Medium | Amazon, Google | [LC 240](https://leetcode.com/problems/search-a-2d-matrix-ii/) |
| 6 | Game of Life | Medium | Google, Amazon | [LC 289](https://leetcode.com/problems/game-of-life/) |
| 7 | Diagonal Traverse | Medium | eBay, FB | [LC 498](https://leetcode.com/problems/diagonal-traverse/) |
| 8 | Word Search | Medium | Amazon, MSFT | [LC 79](https://leetcode.com/problems/word-search/) |

---

## 10. Subarray Tricks

### 10.1 Boyer-Moore Majority Vote

Find the element appearing `> n/2` times in `O(n)` time and `O(1)` space.

```java
// LC 169 - Majority Element: Find the element appearing more than n/2 times using Boyer-Moore vote
// Time: O(n) | Space: O(1)
public int majorityElement(int[] nums) {
    int candidate = 0, count = 0;
    for (int n : nums) {
        if (count == 0) candidate = n;
        count += (n == candidate) ? 1 : -1;
    }
    return candidate;
}
```

**Intuition**: Imagine candidates "fighting" — every non-candidate cancels one candidate. The
true majority survives because it outnumbers everyone else combined.

### 10.2 Next Permutation (LC 31)

A clever in-place algorithm worth memorizing because it shows up in interviews.

```java
// LC 31 - Next Permutation: Rearrange the array in-place to the lexicographically next greater permutation
// Time: O(n) | Space: O(1)
public void nextPermutation(int[] a) {
    int i = a.length - 2;
    while (i >= 0 && a[i] >= a[i + 1]) i--;          // find first descending from right
    if (i >= 0) {
        int j = a.length - 1;
        while (a[j] <= a[i]) j--;                     // find element just bigger than a[i]
        int t = a[i]; a[i] = a[j]; a[j] = t;
    }
    // reverse the suffix
    for (int l = i + 1, r = a.length - 1; l < r; l++, r--) {
        int t = a[l]; a[l] = a[r]; a[r] = t;
    }
}
```

### Practice — Subarray Tricks

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Majority Element | Easy | Amazon, JP Morgan | [LC 169](https://leetcode.com/problems/majority-element/) |
| 2 | Majority Element II (n/3 times) | Medium | Amazon | [LC 229](https://leetcode.com/problems/majority-element-ii/) |
| 3 | Next Permutation | Medium | FB, Google, Amazon | [LC 31](https://leetcode.com/problems/next-permutation/) |
| 4 | Best Time to Buy and Sell Stock | Easy | Amazon, MSFT, JP Morgan | [LC 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) |
| 5 | Best Time to Buy and Sell Stock II | Medium | Amazon, MSFT, Bloomberg | [LC 122](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) |
| 6 | Gas Station | Medium | Amazon, Google | [LC 134](https://leetcode.com/problems/gas-station/) |

---

## Topic Summary — How to Recognize the Right Pattern

```
Sorted array? → Two Pointers OR Binary Search
Contiguous (sub)array w/ constraint? → Sliding Window
Subarray sum / range query? → Prefix Sum (+ HashMap)
Maximum subarray sum? → Kadane
Range 1..n problem with missing/dup? → Cyclic Sort
Find element / boundary in sorted? → Binary Search
Intervals? → Sort + Merge
2D grid? → DFS/BFS (see Graphs) OR Spiral/Rotate template
Majority / pair-fighting? → Boyer-Moore
```

---

> Next: [`02-strings.md`](./02-strings.md) — strings reuse 80% of these patterns.


---

# 02 — Strings

> Strings appear in **every interview**, especially at JP Morgan, Microsoft, Salesforce.
> Most "hard" string problems are just **Two Pointers, Sliding Window, or HashMap** in disguise.

## Patterns Covered

1. [Two Pointers on Strings](#1-two-pointers-on-strings)
   - 1.1 Palindrome Check (Opposite Direction)
   - 1.2 Reverse In Place
   - 1.3 Compare / Skip Characters
2. [Pattern Matching](#2-pattern-matching)
   - 2.1 Naive
   - 2.2 KMP (Knuth–Morris–Pratt)
   - 2.3 Rabin–Karp (Rolling Hash)
3. [Sliding Window on Strings](#3-sliding-window-on-strings)
   - 3.1 Anagram / Permutation
   - 3.2 Longest/Shortest Substring with Constraint
4. [String Manipulation & Encoding](#4-string-manipulation--encoding)
   - 4.1 Anagram Grouping
   - 4.2 String Compression / Run-Length
   - 4.3 atoi / itoa Parsing
   - 4.4 Encoding & Decoding

---

## Java String Cheatsheet (read this first)

```java
String s = "hello";
char c = s.charAt(0);              // 'h'
int len = s.length();
char[] arr = s.toCharArray();
String back = new String(arr);
String sub = s.substring(1, 4);    // "ell"  — [start, end)
boolean eq = s.equals("hello");    // NEVER use ==
int cmp = s.compareTo("world");
String low = s.toLowerCase();
String trim = s.trim();
String[] parts = "a,b,c".split(","); // ["a","b","c"]
String joined = String.join("-", parts); // "a-b-c"

// Build strings efficiently — STRING IS IMMUTABLE in Java
StringBuilder sb = new StringBuilder();
sb.append('a').append("bc").append(123);
sb.reverse();
sb.deleteCharAt(0);
String result = sb.toString();
```

> **Performance pitfall**: never do `result = result + ch` in a loop. Use `StringBuilder`.
> Concatenating with `+` is `O(n²)` total.

---

## 1. Two Pointers on Strings

### 1.1 Palindrome Check (Opposite Direction)

```java
// LC 125 - Valid Palindrome: Check if string is a palindrome considering only alphanumeric chars (case-insensitive)
// Time: O(n) | Space: O(1)
public boolean isPalindrome(String s) {
    int l = 0, r = s.length() - 1;
    while (l < r) {
        while (l < r && !Character.isLetterOrDigit(s.charAt(l))) l++;
        while (l < r && !Character.isLetterOrDigit(s.charAt(r))) r--;
        if (Character.toLowerCase(s.charAt(l)) != Character.toLowerCase(s.charAt(r))) return false;
        l++; r--;
    }
    return true;
}
```

### 1.2 Reverse In Place

```java
// LC 344 - Reverse String: Reverse a character array in place
// Time: O(n) | Space: O(1)
public void reverseString(char[] s) {
    int l = 0, r = s.length - 1;
    while (l < r) { char t = s[l]; s[l++] = s[r]; s[r--] = t; }
}
```

### 1.3 Compare With Skip / Backspace

```java
// LC 844 - Backspace String Compare: Return true if two strings are equal after processing '#' backspaces
// Time: O(n + m) | Space: O(1)
public boolean backspaceCompare(String s, String t) {
    int i = s.length() - 1, j = t.length() - 1;
    while (i >= 0 || j >= 0) {
        i = nextValid(s, i);
        j = nextValid(t, j);
        char a = i >= 0 ? s.charAt(i) : '#';
        char b = j >= 0 ? t.charAt(j) : '#';
        if (a != b) return false;
        i--; j--;
    }
    return true;
}
private int nextValid(String s, int i) {
    int back = 0;
    while (i >= 0) {
        if (s.charAt(i) == '#') { back++; i--; }
        else if (back > 0)       { back--; i--; }
        else return i;
    }
    return -1;
}
```

**Trick**: When characters can be deleted/skipped, scanning **from the end** is often cleanest.

### Sub-pattern: Expand Around Center (Palindrome Substrings)

```java
// LC 5 - Longest Palindromic Substring: Return the longest palindromic substring of s
// Time: O(n^2) | Space: O(1)
public String longestPalindrome(String s) {
    if (s == null || s.isEmpty()) return "";
    int start = 0, end = 0;
    for (int i = 0; i < s.length(); i++) {
        int[] odd  = expand(s, i, i);
        int[] even = expand(s, i, i + 1);
        int[] best = (odd[1] - odd[0]) > (even[1] - even[0]) ? odd : even;
        if ((best[1] - best[0]) > (end - start)) { start = best[0]; end = best[1]; }
    }
    return s.substring(start, end + 1);
}
private int[] expand(String s, int l, int r) {
    while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) { l--; r++; }
    return new int[]{l + 1, r - 1};
}
```

**Mnemonic**: *"For every center, expand. Try both odd and even centers."*  Time: `O(n²)`, Space: `O(1)`.

### Practice — Two Pointers on Strings

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Reverse String | Easy | Apple, MSFT | [LC 344](https://leetcode.com/problems/reverse-string/) |
| 2 | Valid Palindrome | Easy | FB, MSFT | [LC 125](https://leetcode.com/problems/valid-palindrome/) |
| 3 | Valid Palindrome II (delete one char) | Easy | FB | [LC 680](https://leetcode.com/problems/valid-palindrome-ii/) |
| 4 | Backspace String Compare | Easy | Google, FB | [LC 844](https://leetcode.com/problems/backspace-string-compare/) |
| 5 | Reverse Words in a String | Medium | MSFT, Apple, JP Morgan | [LC 151](https://leetcode.com/problems/reverse-words-in-a-string/) |
| 6 | Longest Palindromic Substring | Medium | Amazon, MSFT, Apple | [LC 5](https://leetcode.com/problems/longest-palindromic-substring/) |
| 7 | Palindromic Substrings (count) | Medium | FB, Amazon | [LC 647](https://leetcode.com/problems/palindromic-substrings/) |
| 8 | Reverse Vowels of a String | Easy | Amazon | [LC 345](https://leetcode.com/problems/reverse-vowels-of-a-string/) |

---

## 2. Pattern Matching

### Concept

Find occurrences of pattern `P` (length `m`) inside text `T` (length `n`).

| Algorithm   | Time            | Use when |
|-------------|-----------------|----------|
| Naive       | O(n·m)          | Small input, simplest code |
| KMP         | O(n + m)        | Need worst-case linear, no hashing |
| Rabin-Karp  | O(n + m) avg, O(n·m) worst | Multiple patterns, plagiarism, anagram-like |
| Z-algorithm | O(n + m)        | Concatenated `P$T` trick |

### 2.1 Naive

```java
// LC 28 - Find the Index of the First Occurrence: Return index of first occurrence of needle in haystack, or -1
// Time: O(n*m) | Space: O(1)
public int strStr(String haystack, String needle) {
    int n = haystack.length(), m = needle.length();
    for (int i = 0; i <= n - m; i++) {
        int j = 0;
        while (j < m && haystack.charAt(i + j) == needle.charAt(j)) j++;
        if (j == m) return i;
    }
    return -1;
}
```

### 2.2 KMP — Knuth–Morris–Pratt

KMP precomputes a `lps[]` (Longest **Prefix** that is also a **Suffix**) so when a mismatch happens
we don't restart from `i+1` — we jump using the table.

```java
// KMP pattern matching: Find first occurrence of pat in text using the LPS (longest prefix-suffix) table
// Time: O(n + m) | Space: O(m)
public int kmp(String text, String pat) {
    int[] lps = buildLps(pat);
    int i = 0, j = 0;
    while (i < text.length()) {
        if (text.charAt(i) == pat.charAt(j)) { i++; j++;
            if (j == pat.length()) return i - j;
        } else if (j > 0) {
            j = lps[j - 1];                        // skip ahead in pattern
        } else {
            i++;
        }
    }
    return -1;
}
private int[] buildLps(String p) {
    int[] lps = new int[p.length()];
    int len = 0;
    for (int i = 1; i < p.length(); ) {
        if (p.charAt(i) == p.charAt(len)) { lps[i++] = ++len; }
        else if (len > 0) { len = lps[len - 1]; }
        else { lps[i++] = 0; }
    }
    return lps;
}
```

**Mnemonic for `lps[]`**: *"How many characters at the **prefix end** also match the suffix?"*
This tells you "after a mismatch at position `j`, what's the longest already-matched prefix I can reuse?".

### 2.3 Rabin-Karp (Rolling Hash)

Compare pattern hash with rolling hashes of every substring of length `m`.
On hash match, verify char-by-char (to defeat collisions).

```java
// Rabin-Karp pattern matching: Find first occurrence of p in t using a rolling polynomial hash
// Time: O(n + m) average, O(n*m) worst | Space: O(1)
public int rabinKarp(String t, String p) {
    final int BASE = 256, MOD = 1_000_000_007;
    int n = t.length(), m = p.length();
    if (m > n) return -1;
    long pHash = 0, tHash = 0, h = 1;
    for (int i = 0; i < m - 1; i++) h = (h * BASE) % MOD;
    for (int i = 0; i < m; i++) {
        pHash = (pHash * BASE + p.charAt(i)) % MOD;
        tHash = (tHash * BASE + t.charAt(i)) % MOD;
    }
    for (int i = 0; i <= n - m; i++) {
        if (pHash == tHash && t.substring(i, i + m).equals(p)) return i;
        if (i < n - m) {
            tHash = ((tHash - t.charAt(i) * h) * BASE + t.charAt(i + m)) % MOD;
            if (tHash < 0) tHash += MOD;
        }
    }
    return -1;
}
```

### Practice — Pattern Matching

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Find the Index of the First Occurrence in a String | Easy | Amazon, FB | [LC 28](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) |
| 2 | Repeated Substring Pattern | Easy | Amazon | [LC 459](https://leetcode.com/problems/repeated-substring-pattern/) |
| 3 | Longest Happy Prefix | Hard | Google | [LC 1392](https://leetcode.com/problems/longest-happy-prefix/) |
| 4 | Shortest Palindrome | Hard | Google, Amazon | [LC 214](https://leetcode.com/problems/shortest-palindrome/) |
| 5 | Repeated DNA Sequences (Rabin-Karp) | Medium | LinkedIn | [LC 187](https://leetcode.com/problems/repeated-dna-sequences/) |
| 6 | Longest Duplicate Substring | Hard | Google | [LC 1044](https://leetcode.com/problems/longest-duplicate-substring/) |

---

## 3. Sliding Window on Strings

The same template as Arrays — but with character counts.

### 3.1 Anagram / Permutation in String

```java
// LC 567 - Permutation in String: Return true if s2 contains any permutation of s1 as a substring
// Time: O(n) | Space: O(1) (fixed 26-size count arrays)
public boolean checkInclusion(String s1, String s2) {
    if (s1.length() > s2.length()) return false;
    int[] need = new int[26], have = new int[26];
    for (char c : s1.toCharArray()) need[c - 'a']++;
    int k = s1.length();
    for (int i = 0; i < s2.length(); i++) {
        have[s2.charAt(i) - 'a']++;
        if (i >= k) have[s2.charAt(i - k) - 'a']--;     // shrink
        if (Arrays.equals(have, need)) return true;
    }
    return false;
}
```

### 3.2 Minimum Window Substring (the "boss fight" of sliding window)

```java
// LC 76 - Minimum Window Substring: Find the shortest substring of s containing all chars of t with counts
// Time: O(n + m) | Space: O(1) (fixed 128-size count array)
public String minWindow(String s, String t) {
    if (s.length() < t.length()) return "";
    int[] need = new int[128];
    for (char c : t.toCharArray()) need[c]++;
    int required = t.length(), l = 0, bestLen = Integer.MAX_VALUE, bestL = 0;
    for (int r = 0; r < s.length(); r++) {
        if (need[s.charAt(r)]-- > 0) required--;
        while (required == 0) {
            if (r - l + 1 < bestLen) { bestLen = r - l + 1; bestL = l; }
            if (++need[s.charAt(l++)] > 0) required++;
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestL, bestL + bestLen);
}
```

**Mnemonic**: *"need[]" tracks what we still need. `required` is the count of chars short.
Expand right until `required == 0`, then shrink left while still valid.*

### Practice — Sliding Window on Strings

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Longest Substring Without Repeating Characters | Medium | Amazon, MSFT, Bloomberg | [LC 3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) |
| 2 | Permutation in String | Medium | MSFT, Amazon | [LC 567](https://leetcode.com/problems/permutation-in-string/) |
| 3 | Find All Anagrams in a String | Medium | Amazon, Uber | [LC 438](https://leetcode.com/problems/find-all-anagrams-in-a-string/) |
| 4 | Minimum Window Substring | Hard | Amazon, MSFT, FB, Salesforce | [LC 76](https://leetcode.com/problems/minimum-window-substring/) |
| 5 | Longest Repeating Character Replacement | Medium | Google, Amazon | [LC 424](https://leetcode.com/problems/longest-repeating-character-replacement/) |
| 6 | Longest Substring with At Most K Distinct Characters | Medium | Amazon, Google | [LC 340](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/) |
| 7 | Substring with Concatenation of All Words | Hard | Amazon, FB | [LC 30](https://leetcode.com/problems/substring-with-concatenation-of-all-words/) |
| 8 | Longest Substring with At Least K Repeating Chars | Medium | Amazon | [LC 395](https://leetcode.com/problems/longest-substring-with-at-least-k-repeating-characters/) |

---

## 4. String Manipulation & Encoding

### 4.1 Anagram Grouping (Sort or Count Key)

```java
// LC 49 - Group Anagrams: Group strings that are anagrams of each other into sublists
// Time: O(n * k log k) | Space: O(n * k) where k is max string length
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> map = new HashMap<>();
    for (String s : strs) {
        char[] arr = s.toCharArray();
        Arrays.sort(arr);                // canonical key by sort
        map.computeIfAbsent(new String(arr), k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(map.values());
}
```

Faster key: a `26`-int signature `"a3b1c2..."` (avoids `O(k log k)` sort).

### 4.2 String Compression / Run-Length

```java
// LC 443 - String Compression: Compress runs of repeated chars in place and return the new length
// Time: O(n) | Space: O(1)
public int compress(char[] chars) {
    int write = 0, read = 0;
    while (read < chars.length) {
        char c = chars[read];
        int count = 0;
        while (read < chars.length && chars[read] == c) { read++; count++; }
        chars[write++] = c;
        if (count > 1) {
            for (char d : Integer.toString(count).toCharArray()) chars[write++] = d;
        }
    }
    return write;
}
```

### 4.3 atoi / itoa Parsing

```java
// LC 8 - String to Integer (atoi): Parse the leading signed integer from a string, clamping to 32-bit range
// Time: O(n) | Space: O(1)
public int myAtoi(String s) {
    int i = 0, n = s.length(), sign = 1;
    long result = 0;
    while (i < n && s.charAt(i) == ' ') i++;
    if (i < n && (s.charAt(i) == '+' || s.charAt(i) == '-'))
        sign = s.charAt(i++) == '-' ? -1 : 1;
    while (i < n && Character.isDigit(s.charAt(i))) {
        result = result * 10 + (s.charAt(i) - '0');
        if (sign * result > Integer.MAX_VALUE) return Integer.MAX_VALUE;
        if (sign * result < Integer.MIN_VALUE) return Integer.MIN_VALUE;
        i++;
    }
    return (int)(sign * result);
}
```

### 4.4 Encode/Decode (custom serialization)

```java
// LC 271 - Encode and Decode Strings: Serialize and deserialize a list of strings using length-prefix framing
// Time: O(n) encode, O(n) decode | Space: O(n)
public String encode(List<String> strs) {
    StringBuilder sb = new StringBuilder();
    for (String s : strs) sb.append(s.length()).append('#').append(s);
    return sb.toString();
}
public List<String> decode(String s) {
    List<String> res = new ArrayList<>();
    int i = 0;
    while (i < s.length()) {
        int j = s.indexOf('#', i);
        int len = Integer.parseInt(s.substring(i, j));
        res.add(s.substring(j + 1, j + 1 + len));
        i = j + 1 + len;
    }
    return res;
}
```

**Mnemonic**: *"Length prefix + delimiter is collision-proof."* (Important for systems-design too.)

### Practice — String Manipulation

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Valid Anagram | Easy | Amazon, MSFT | [LC 242](https://leetcode.com/problems/valid-anagram/) |
| 2 | Group Anagrams | Medium | Amazon, MSFT, Salesforce | [LC 49](https://leetcode.com/problems/group-anagrams/) |
| 3 | String Compression | Medium | MSFT, Amazon | [LC 443](https://leetcode.com/problems/string-compression/) |
| 4 | String to Integer (atoi) | Medium | MSFT, FB, Amazon | [LC 8](https://leetcode.com/problems/string-to-integer-atoi/) |
| 5 | Encode and Decode Strings | Medium | Google, FB | [LC 271](https://leetcode.com/problems/encode-and-decode-strings/) |
| 6 | Multiply Strings | Medium | FB, Amazon | [LC 43](https://leetcode.com/problems/multiply-strings/) |
| 7 | Add Strings | Easy | FB, Amazon | [LC 415](https://leetcode.com/problems/add-strings/) |
| 8 | Roman to Integer | Easy | Amazon, Apple, JP Morgan | [LC 13](https://leetcode.com/problems/roman-to-integer/) |
| 9 | Integer to Roman | Medium | Amazon, JP Morgan | [LC 12](https://leetcode.com/problems/integer-to-roman/) |
| 10 | Excel Sheet Column Title | Easy | MSFT, Salesforce | [LC 168](https://leetcode.com/problems/excel-sheet-column-title/) |

---

## Topic Summary

```
Palindrome / reverse?         → Two Pointers (l, r)
Find pattern in text?         → KMP / Rabin-Karp (or just String.indexOf for interview!)
Anagram / permutation?        → Sliding Window with int[26] count
Longest substring w/ rule?    → Variable Sliding Window
Modify in place w/ skips?     → Two Pointers from the END
Group strings by signature?   → HashMap with canonical key (sorted chars or int[26] signature)
```

**Top performance pitfall**: Concatenating with `+` in a loop is `O(n²)`. Use `StringBuilder`.

---

> Next: [`03-hashmap.md`](./03-hashmap.md) — the unsung hero of every interview.


---

# 03 — Hash Map

> If you can identify a HashMap problem, you've already solved it.
> ~25% of array/string interview questions reduce to *"can I store something I've seen before?"*.

## Patterns Covered

1. [Frequency Based](#1-frequency-based)
2. [Lookup Based (complement / pair)](#2-lookup-based)
3. [Set Based (de-dup, existence)](#3-set-based)
4. [Index Mapping](#4-index-mapping)
5. [Grouping Pattern (bucket by key)](#5-grouping-pattern)

---

## Java HashMap Cheatsheet

```java
Map<String, Integer> map = new HashMap<>();
map.put("a", 1);
map.get("a");                         // 1
map.getOrDefault("b", 0);             // 0
map.containsKey("a");                 // true
map.remove("a");
map.size();
map.merge("a", 1, Integer::sum);      // <- VERY useful for frequency
map.computeIfAbsent("k", k -> new ArrayList<>()).add(42);  // grouping pattern

for (Map.Entry<String,Integer> e : map.entrySet()) {
    e.getKey(); e.getValue();
}

Set<Integer> set = new HashSet<>();
set.add(1); set.contains(1); set.remove(1);

// LinkedHashMap → preserves insertion order (handy for LRU)
// TreeMap         → keys sorted, O(log n) ops
```

**Performance gotcha**: A `HashMap<Integer,Integer>` boxes every key and value. For tight loops on
known small ranges (like ASCII chars or `0..n`), use `int[]` instead — 10× faster.

---

## 1. Frequency Based

### Concept

Count occurrences of each element. Fundamental for: anagrams, top-K, majority, mode.

```java
// Frequency map helper: Count occurrences of each value in nums
// Time: O(n) | Space: O(k) where k is the number of distinct values
public Map<Integer, Integer> frequency(int[] nums) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);
    return freq;
}
```

### Example: Valid Anagram

```java
// LC 242 - Valid Anagram: Return true if t is an anagram of s (same chars with the same counts)
// Time: O(n) | Space: O(1) (fixed 26-size count array)
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    int[] count = new int[26];                       // faster than HashMap for ASCII
    for (int i = 0; i < s.length(); i++) {
        count[s.charAt(i) - 'a']++;
        count[t.charAt(i) - 'a']--;
    }
    for (int c : count) if (c != 0) return false;
    return true;
}
```

**Trick**: For lowercase English, `int[26]` beats `HashMap`. For ASCII, `int[128]`. For Unicode, fall back to `HashMap`.

### Example: First Unique Character

```java
// LC 387 - First Unique Character in a String: Return the index of the first non-repeating character, or -1
// Time: O(n) | Space: O(1) (fixed 26-size count array)
public int firstUniqChar(String s) {
    int[] count = new int[26];
    for (char c : s.toCharArray()) count[c - 'a']++;
    for (int i = 0; i < s.length(); i++)
        if (count[s.charAt(i) - 'a'] == 1) return i;
    return -1;
}
```

### Practice — Frequency

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Valid Anagram | Easy | Amazon, MSFT, JP Morgan | [LC 242](https://leetcode.com/problems/valid-anagram/) |
| 2 | First Unique Character in a String | Easy | Amazon, MSFT, Bloomberg | [LC 387](https://leetcode.com/problems/first-unique-character-in-a-string/) |
| 3 | Majority Element | Easy | Amazon, JP Morgan | [LC 169](https://leetcode.com/problems/majority-element/) |
| 4 | Top K Frequent Elements | Medium | Amazon, FB, Salesforce | [LC 347](https://leetcode.com/problems/top-k-frequent-elements/) |
| 5 | Sort Characters By Frequency | Medium | Amazon | [LC 451](https://leetcode.com/problems/sort-characters-by-frequency/) |
| 6 | Find All Anagrams in a String | Medium | Amazon | [LC 438](https://leetcode.com/problems/find-all-anagrams-in-a-string/) |
| 7 | Subarray Sum Equals K | Medium | FB, Amazon, Salesforce | [LC 560](https://leetcode.com/problems/subarray-sum-equals-k/) |

---

## 2. Lookup Based

### Concept

For every element, look for a **complement** that satisfies the condition. The classic *"two sum"* trick.

```java
// LC 1 - Two Sum: Return indices of the two numbers in nums that add up to target
// Time: O(n) | Space: O(n)
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (seen.containsKey(complement)) return new int[]{ seen.get(complement), i };
        seen.put(nums[i], i);
    }
    return new int[]{-1, -1};
}
```

**Mnemonic**: *"For each x, do I need y = target - x ? Have I seen y ?"*

### Example: Subarray Sum Equals K (recap from Arrays)

```java
// LC 560 - Subarray Sum Equals K: Count contiguous subarrays whose sum equals k using prefix-sum counts
// Time: O(n) | Space: O(n)
public int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> prefix = new HashMap<>();
    prefix.put(0, 1);
    int sum = 0, count = 0;
    for (int n : nums) {
        sum += n;
        count += prefix.getOrDefault(sum - k, 0);
        prefix.merge(sum, 1, Integer::sum);
    }
    return count;
}
```

### Practice — Lookup

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Two Sum | Easy | Amazon, MSFT, Apple, JP Morgan | [LC 1](https://leetcode.com/problems/two-sum/) |
| 2 | Subarray Sum Equals K | Medium | FB, Amazon | [LC 560](https://leetcode.com/problems/subarray-sum-equals-k/) |
| 3 | 4Sum II | Medium | Amazon | [LC 454](https://leetcode.com/problems/4sum-ii/) |
| 4 | Pairs of Songs With Total Durations Divisible by 60 | Medium | Amazon, Salesforce | [LC 1010](https://leetcode.com/problems/pairs-of-songs-with-total-durations-divisible-by-60/) |
| 5 | Two Sum II — Input Array is Sorted | Medium | Amazon, Apple | [LC 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) |
| 6 | Continuous Subarray Sum (multiple of k) | Medium | FB, Amazon | [LC 523](https://leetcode.com/problems/continuous-subarray-sum/) |

---

## 3. Set Based

### Concept

Use a `HashSet` for **O(1) existence checks** and **automatic de-duplication**.

```java
// LC 217 - Contains Duplicate: Return true if any value appears at least twice in nums
// Time: O(n) | Space: O(n)
public boolean containsDuplicate(int[] nums) {
    Set<Integer> seen = new HashSet<>();
    for (int n : nums) if (!seen.add(n)) return true;     // .add returns false if dup
    return false;
}
```

### Example: Longest Consecutive Sequence (clever set use)

```java
// LC 128 - Longest Consecutive Sequence: Find the length of the longest run of consecutive integers in nums
// Time: O(n) | Space: O(n)
public int longestConsecutive(int[] nums) {
    Set<Integer> set = new HashSet<>();
    for (int n : nums) set.add(n);

    int best = 0;
    for (int n : set) {
        if (set.contains(n - 1)) continue;        // only start from a sequence head
        int curr = n, len = 1;
        while (set.contains(curr + 1)) { curr++; len++; }
        best = Math.max(best, len);
    }
    return best;
}
```

**Trick**: Each element is touched at most twice (once as a "start check", once as a "consecutive check"). The `if (set.contains(n - 1)) continue;` is the magic that makes it `O(n)` not `O(n²)`.

### Practice — Set

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Contains Duplicate | Easy | Amazon, Apple | [LC 217](https://leetcode.com/problems/contains-duplicate/) |
| 2 | Contains Duplicate II | Easy | FB, Amazon | [LC 219](https://leetcode.com/problems/contains-duplicate-ii/) |
| 3 | Intersection of Two Arrays | Easy | FB, Amazon | [LC 349](https://leetcode.com/problems/intersection-of-two-arrays/) |
| 4 | Intersection of Two Arrays II | Easy | FB, Amazon | [LC 350](https://leetcode.com/problems/intersection-of-two-arrays-ii/) |
| 5 | Happy Number | Easy | Amazon, JP Morgan | [LC 202](https://leetcode.com/problems/happy-number/) |
| 6 | Longest Consecutive Sequence | Medium | Amazon, Google, Salesforce | [LC 128](https://leetcode.com/problems/longest-consecutive-sequence/) |
| 7 | Single Number | Easy | Amazon (use XOR too) | [LC 136](https://leetcode.com/problems/single-number/) |

---

## 4. Index Mapping

### Concept

Map a value → its index (or list of indices). Useful for "where did I last see X?" problems.

```java
// LC 1 (already shown) uses index mapping
// LC 219 - Contains Duplicate II: Return true if any two equal values sit within k indices of each other
// Time: O(n) | Space: O(min(n, k))
public boolean containsNearbyDuplicate(int[] nums, int k) {
    Map<Integer, Integer> lastIdx = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        if (lastIdx.containsKey(nums[i]) && i - lastIdx.get(nums[i]) <= k) return true;
        lastIdx.put(nums[i], i);
    }
    return false;
}
```

### Example: LRU Cache (HashMap + Doubly Linked List)

```java
// LC 146 - LRU Cache: Design a fixed-capacity cache with O(1) get/put that evicts the least recently used key
// Time: O(1) per op | Space: O(capacity)
class LRUCache {
    private static class Node {
        int key, val; Node prev, next;
        Node(int k, int v) { key = k; val = v; }
    }
    private final int capacity;
    private final Map<Integer, Node> map = new HashMap<>();
    private final Node head = new Node(0, 0), tail = new Node(0, 0);

    public LRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail; tail.prev = head;
    }
    public int get(int key) {
        if (!map.containsKey(key)) return -1;
        Node n = map.get(key);
        moveToFront(n);
        return n.val;
    }
    public void put(int key, int value) {
        if (map.containsKey(key)) {
            Node n = map.get(key);
            n.val = value;
            moveToFront(n);
        } else {
            if (map.size() == capacity) {
                Node lru = tail.prev;
                remove(lru);
                map.remove(lru.key);
            }
            Node n = new Node(key, value);
            addToFront(n);
            map.put(key, n);
        }
    }
    private void remove(Node n) { n.prev.next = n.next; n.next.prev = n.prev; }
    private void addToFront(Node n) {
        n.next = head.next; n.prev = head;
        head.next.prev = n; head.next = n;
    }
    private void moveToFront(Node n) { remove(n); addToFront(n); }
}
```

**Mnemonic**: *"HashMap for O(1) lookup, Doubly Linked List for O(1) reorder."* This is **the** classic
systems-design / DSA hybrid question. Microsoft and Amazon ask it constantly.

> Shortcut: in interviews where you're allowed, just use `LinkedHashMap` with `accessOrder=true`.

### Practice — Index Mapping / Cache

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Two Sum | Easy | Universally asked | [LC 1](https://leetcode.com/problems/two-sum/) |
| 2 | Contains Duplicate II | Easy | FB | [LC 219](https://leetcode.com/problems/contains-duplicate-ii/) |
| 3 | LRU Cache | Medium | Amazon, MSFT, Apple, JP Morgan | [LC 146](https://leetcode.com/problems/lru-cache/) |
| 4 | LFU Cache | Hard | Amazon, MSFT | [LC 460](https://leetcode.com/problems/lfu-cache/) |
| 5 | Insert Delete GetRandom O(1) | Medium | Amazon, FB | [LC 380](https://leetcode.com/problems/insert-delete-getrandom-o1/) |
| 6 | Design HashMap | Easy | Amazon | [LC 706](https://leetcode.com/problems/design-hashmap/) |
| 7 | Time Based Key-Value Store | Medium | Google | [LC 981](https://leetcode.com/problems/time-based-key-value-store/) |

---

## 5. Grouping Pattern

### Concept

Bucket items by some derived key, e.g. *anagrams* keyed by sorted-letters, *coordinates* keyed by hash.

```java
// LC 49 - Group Anagrams: Bucket strings sharing the same sorted-letters key into anagram groups
// Time: O(n * k log k) | Space: O(n * k) where k is max string length
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> map = new HashMap<>();
    for (String s : strs) {
        char[] arr = s.toCharArray();
        Arrays.sort(arr);
        map.computeIfAbsent(new String(arr), k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(map.values());
}
```

### Example: Group Shifted Strings

```java
// LC 249 - Group Shifted Strings: Group strings that are cyclic shifts of each other (e.g. "abc", "bcd", "xyz")
// Time: O(n * k) | Space: O(n * k) where k is max string length
public List<List<String>> groupStrings(String[] strs) {
    Map<String, List<String>> map = new HashMap<>();
    for (String s : strs) {
        StringBuilder key = new StringBuilder();
        for (int i = 1; i < s.length(); i++) {
            int diff = (s.charAt(i) - s.charAt(i - 1) + 26) % 26;
            key.append(diff).append(',');
        }
        map.computeIfAbsent(key.toString(), k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(map.values());
}
```

**Trick**: Design the **canonical key** carefully. Two items belong to the same group iff their keys are equal.

### Practice — Grouping

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Group Anagrams | Medium | Amazon, MSFT, Salesforce | [LC 49](https://leetcode.com/problems/group-anagrams/) |
| 2 | Group Shifted Strings | Medium | Google, Bloomberg | [LC 249](https://leetcode.com/problems/group-shifted-strings/) |
| 3 | Bulls and Cows | Medium | Amazon | [LC 299](https://leetcode.com/problems/bulls-and-cows/) |
| 4 | Isomorphic Strings | Easy | LinkedIn | [LC 205](https://leetcode.com/problems/isomorphic-strings/) |
| 5 | Word Pattern | Easy | Amazon | [LC 290](https://leetcode.com/problems/word-pattern/) |
| 6 | Find All Duplicates in an Array | Medium | Amazon | [LC 442](https://leetcode.com/problems/find-all-duplicates-in-an-array/) |

---

## Topic Summary

```
"Pair / complement"     → Lookup with HashMap
"Frequency / count"     → Frequency map (or int[26]/int[128])
"Has been seen before?" → HashSet
"Where did I see it?"   → value → index map
"Group by ..."          → key bucket via computeIfAbsent
"O(1) get + O(1) order" → HashMap + Doubly Linked List (LRU)
```

**Top tips:**
- Always start with `Map<K,V>` brain, not arrays — many `O(n²)` solutions become `O(n)` instantly.
- Use `int[]` if the key universe is bounded (e.g. `int[26]` for a-z).
- `merge(k, 1, Integer::sum)` is the cleanest way to count.
- `computeIfAbsent` is the cleanest way to group.

---

> Next: [`04-stack.md`](./04-stack.md) — and meet the **Monotonic Stack**, an interviewer favorite.


---

# 04 — Stack

> "If the problem says **next greater / smaller**, **valid parentheses**, or **histogram** — reach for a stack."

A stack is a LIFO container. In Java, **always use `ArrayDeque`** (faster, non-synchronized) instead of `Stack`.

```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1); stack.push(2);
stack.peek();   // 2
stack.pop();    // 2
stack.isEmpty();
```

## Patterns Covered

1. [Monotonic Stack](#1-monotonic-stack)
2. [Nearest Element (Greater/Smaller, Left/Right)](#2-nearest-element)
3. [Range / Span Problems](#3-range--span)
4. [Min / Max Stack](#4-min--max-stack)
5. [Expression Handling (Parentheses, Eval, Postfix)](#5-expression-handling)
6. [Histogram Pattern](#6-histogram-pattern)

---

## 1. Monotonic Stack

### Concept

A stack whose elements are kept in **monotonic order** (strictly increasing OR strictly decreasing).
When a new element violates the order, you `pop` until it fits.

```
Increasing  stack:   bottom [1, 3, 5, 7] top    (each push: pop while top >= newVal)
Decreasing  stack:   bottom [9, 7, 5, 3] top    (each push: pop while top <= newVal)
```

**The rule of thumb:**
- *"Find next **greater** element"* → use **decreasing** stack (because we pop when something bigger comes).
- *"Find next **smaller** element"* → use **increasing** stack.

### Generic Template (next-greater on the right)

```java
// Monotonic stack template: For each index, find the next greater element to the right (-1 if none)
// Time: O(n) | Space: O(n)
public int[] nextGreaterRight(int[] nums) {
    int n = nums.length;
    int[] res = new int[n];
    Arrays.fill(res, -1);
    Deque<Integer> stack = new ArrayDeque<>();    // stack of INDICES (not values)
    for (int i = 0; i < n; i++) {
        while (!stack.isEmpty() && nums[stack.peek()] < nums[i]) {
            res[stack.pop()] = nums[i];
        }
        stack.push(i);
    }
    return res;
}
```

**Mnemonic**: *"Push indices, not values. When current beats the top, the top has found its answer."*

### Practice — Monotonic Stack

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Next Greater Element I | Easy | Amazon, Bloomberg | [LC 496](https://leetcode.com/problems/next-greater-element-i/) |
| 2 | Daily Temperatures | Medium | Amazon, Google, Salesforce | [LC 739](https://leetcode.com/problems/daily-temperatures/) |
| 3 | Next Greater Element II (circular) | Medium | Amazon, Google | [LC 503](https://leetcode.com/problems/next-greater-element-ii/) |
| 4 | Sum of Subarray Minimums | Medium | Amazon | [LC 907](https://leetcode.com/problems/sum-of-subarray-minimums/) |
| 5 | Largest Rectangle in Histogram | Hard | Amazon, MSFT, Google | [LC 84](https://leetcode.com/problems/largest-rectangle-in-histogram/) |
| 6 | Maximal Rectangle | Hard | FB, Google | [LC 85](https://leetcode.com/problems/maximal-rectangle/) |
| 7 | Trapping Rain Water | Hard | Amazon, MSFT, Goldman | [LC 42](https://leetcode.com/problems/trapping-rain-water/) |
| 8 | Remove K Digits | Medium | Amazon | [LC 402](https://leetcode.com/problems/remove-k-digits/) |

---

## 2. Nearest Element

### 2.1 Next Greater on the Right

(See template above — `< nums[i]` pops; replace with `<=` for *strictly* greater.)

### 2.2 Next Smaller on the Right

```java
// Monotonic stack template: For each index, find the next smaller element to the right (-1 if none)
// Time: O(n) | Space: O(n)
public int[] nextSmallerRight(int[] nums) {
    int n = nums.length;
    int[] res = new int[n];
    Arrays.fill(res, -1);
    Deque<Integer> stack = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!stack.isEmpty() && nums[stack.peek()] > nums[i]) {
            res[stack.pop()] = nums[i];
        }
        stack.push(i);
    }
    return res;
}
```

### 2.3 Previous Greater / Smaller (just iterate **right-to-left**)

```java
// Monotonic stack template: For each index, find the previous greater element to the left (-1 if none)
// Time: O(n) | Space: O(n)
public int[] prevGreaterLeft(int[] nums) {
    int n = nums.length;
    int[] res = new int[n];
    Arrays.fill(res, -1);
    Deque<Integer> stack = new ArrayDeque<>();
    for (int i = n - 1; i >= 0; i--) {
        while (!stack.isEmpty() && nums[stack.peek()] < nums[i]) {
            res[stack.pop()] = nums[i];
        }
        stack.push(i);
    }
    return res;
}
```

**Memorize this 2x2 table** — it's all you need:

|                 | Next (right→) | Previous (left→) |
|-----------------|---------------|------------------|
| **Greater**     | iterate L→R, pop while top **<** cur | iterate R→L, pop while top **<** cur |
| **Smaller**     | iterate L→R, pop while top **>** cur | iterate R→L, pop while top **>** cur |

### Practice — Nearest Element

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Next Greater Element I | Easy | Amazon | [LC 496](https://leetcode.com/problems/next-greater-element-i/) |
| 2 | Next Greater Element II | Medium | Amazon | [LC 503](https://leetcode.com/problems/next-greater-element-ii/) |
| 3 | Daily Temperatures | Medium | Amazon, Salesforce | [LC 739](https://leetcode.com/problems/daily-temperatures/) |
| 4 | Online Stock Span | Medium | Amazon | [LC 901](https://leetcode.com/problems/online-stock-span/) |
| 5 | Final Prices With a Special Discount in a Shop | Easy | Amazon | [LC 1475](https://leetcode.com/problems/final-prices-with-a-special-discount-in-a-shop/) |
| 6 | Number of Visible People in a Queue | Hard | Google | [LC 1944](https://leetcode.com/problems/number-of-visible-people-in-a-queue/) |

---

## 3. Range / Span

### Concept

A "span" is the count of **consecutive previous elements** ≤ current. Solved with previous-greater-element pattern.

```java
// LC 901 - Online Stock Span: For each streamed price, return count of consecutive prior days with price <= today
// Time: O(1) amortized per call | Space: O(n)
class StockSpanner {
    private final Deque<int[]> stack = new ArrayDeque<>();  // {price, span}
    public int next(int price) {
        int span = 1;
        while (!stack.isEmpty() && stack.peek()[0] <= price) {
            span += stack.pop()[1];
        }
        stack.push(new int[]{price, span});
        return span;
    }
}
```

**Mnemonic**: *"While the previous day was no taller than today, eat it (and inherit its span)."*

### Practice — Range/Span

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Online Stock Span | Medium | Amazon | [LC 901](https://leetcode.com/problems/online-stock-span/) |
| 2 | Sum of Subarray Minimums | Medium | Amazon | [LC 907](https://leetcode.com/problems/sum-of-subarray-minimums/) |
| 3 | Sum of Subarray Ranges | Medium | Amazon | [LC 2104](https://leetcode.com/problems/sum-of-subarray-ranges/) |
| 4 | Maximum Width Ramp | Medium | Google | [LC 962](https://leetcode.com/problems/maximum-width-ramp/) |

---

## 4. Min / Max Stack

### Concept

A stack that supports `push`, `pop`, `top`, **and** `getMin()` (or `getMax()`) — all in `O(1)`.

The trick: store **pairs** `(value, currentMin)` in the stack, OR keep a parallel `minStack`.

```java
// LC 155 - Min Stack: Design a stack that supports push, pop, top, and getMin all in O(1)
// Time: O(1) per op | Space: O(n)
class MinStack {
    private final Deque<int[]> stack = new ArrayDeque<>();   // {val, currentMin}

    public void push(int val) {
        int min = stack.isEmpty() ? val : Math.min(val, stack.peek()[1]);
        stack.push(new int[]{val, min});
    }
    public void pop()    { stack.pop(); }
    public int top()     { return stack.peek()[0]; }
    public int getMin()  { return stack.peek()[1]; }
}
```

**Trick**: Each level of the stack remembers the min **at or below** that level. So popping
restores the previous min for free.

### Practice — Min/Max Stack

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Min Stack | Medium | Amazon, MSFT, Bloomberg, JP Morgan | [LC 155](https://leetcode.com/problems/min-stack/) |
| 2 | Max Stack | Easy | LinkedIn | [LC 716](https://leetcode.com/problems/max-stack/) |
| 3 | Implement Stack using Queues | Easy | MSFT | [LC 225](https://leetcode.com/problems/implement-stack-using-queues/) |
| 4 | Implement Queue using Stacks | Easy | MSFT, Bloomberg | [LC 232](https://leetcode.com/problems/implement-queue-using-stacks/) |

---

## 5. Expression Handling

### 5.1 Valid Parentheses

```java
// LC 20 - Valid Parentheses: Check if a string of brackets ()[]{} is properly nested and matched
// Time: O(n) | Space: O(n)
public boolean isValid(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        if (c == '(') stack.push(')');
        else if (c == '[') stack.push(']');
        else if (c == '{') stack.push('}');
        else if (stack.isEmpty() || stack.pop() != c) return false;
    }
    return stack.isEmpty();
}
```

**Trick**: Push the **matching closer**, not the opener. Then on a closer you just compare.

### 5.2 Evaluate Reverse Polish Notation (Postfix)

```java
// LC 150 - Evaluate Reverse Polish Notation: Evaluate an arithmetic expression given in postfix notation
// Time: O(n) | Space: O(n)
public int evalRPN(String[] tokens) {
    Deque<Integer> stack = new ArrayDeque<>();
    for (String t : tokens) {
        switch (t) {
            case "+", "-", "*", "/" -> {
                int b = stack.pop(), a = stack.pop();
                stack.push(switch (t) {
                    case "+" -> a + b;
                    case "-" -> a - b;
                    case "*" -> a * b;
                    default  -> a / b;
                });
            }
            default -> stack.push(Integer.parseInt(t));
        }
    }
    return stack.pop();
}
```

### 5.3 Basic Calculator (handle parentheses, +, -)

```java
// LC 224 - Basic Calculator: Evaluate an expression string with +, -, parentheses, and non-negative integers
// Time: O(n) | Space: O(n)
public int calculate(String s) {
    Deque<Integer> stack = new ArrayDeque<>();
    int result = 0, sign = 1, num = 0;
    for (char c : s.toCharArray()) {
        if (Character.isDigit(c)) {
            num = num * 10 + (c - '0');
        } else if (c == '+' || c == '-') {
            result += sign * num;
            num = 0;
            sign = (c == '+') ? 1 : -1;
        } else if (c == '(') {
            stack.push(result);
            stack.push(sign);
            result = 0;
            sign = 1;
        } else if (c == ')') {
            result += sign * num;
            num = 0;
            result *= stack.pop();      // restore sign
            result += stack.pop();      // restore previous result
        }
    }
    return result + sign * num;
}
```

**Mnemonic**: *"At `(`, save (result, sign) and reset. At `)`, finish current and merge with saved."*

### 5.4 Infix → Postfix (Shunting Yard, classic CS)

```java
// Shunting Yard algorithm: Convert an infix arithmetic expression to postfix (Reverse Polish) notation
// Time: O(n) | Space: O(n)
public String infixToPostfix(String exp) {
    Map<Character, Integer> prec = Map.of('+', 1, '-', 1, '*', 2, '/', 2, '^', 3);
    StringBuilder out = new StringBuilder();
    Deque<Character> stack = new ArrayDeque<>();
    for (char c : exp.toCharArray()) {
        if (Character.isLetterOrDigit(c)) out.append(c);
        else if (c == '(') stack.push(c);
        else if (c == ')') {
            while (!stack.isEmpty() && stack.peek() != '(') out.append(stack.pop());
            stack.pop();   // discard '('
        } else {
            while (!stack.isEmpty() && stack.peek() != '('
                   && prec.getOrDefault(stack.peek(), 0) >= prec.get(c)) out.append(stack.pop());
            stack.push(c);
        }
    }
    while (!stack.isEmpty()) out.append(stack.pop());
    return out.toString();
}
```

### Practice — Expressions

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Valid Parentheses | Easy | Amazon, MSFT, Apple, JP Morgan | [LC 20](https://leetcode.com/problems/valid-parentheses/) |
| 2 | Generate Parentheses | Medium | Amazon, MSFT | [LC 22](https://leetcode.com/problems/generate-parentheses/) |
| 3 | Evaluate Reverse Polish Notation | Medium | LinkedIn, Amazon, JP Morgan | [LC 150](https://leetcode.com/problems/evaluate-reverse-polish-notation/) |
| 4 | Basic Calculator | Hard | Google, FB, MSFT | [LC 224](https://leetcode.com/problems/basic-calculator/) |
| 5 | Basic Calculator II | Medium | FB, Google | [LC 227](https://leetcode.com/problems/basic-calculator-ii/) |
| 6 | Decode String | Medium | Google, Amazon, FB | [LC 394](https://leetcode.com/problems/decode-string/) |
| 7 | Asteroid Collision | Medium | Amazon, FB | [LC 735](https://leetcode.com/problems/asteroid-collision/) |
| 8 | Remove All Adjacent Duplicates In String | Easy | Amazon, FB | [LC 1047](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string/) |
| 9 | Remove All Adjacent Duplicates II | Medium | LiveRamp | [LC 1209](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string-ii/) |
| 10 | Minimum Remove to Make Valid Parentheses | Medium | FB, Amazon | [LC 1249](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/) |

---

## 6. Histogram Pattern

### Concept

The **Largest Rectangle in Histogram** problem is solved by a single-pass monotonic stack:
for each bar, find the previous-smaller and next-smaller; the rectangle width is `nextSmaller - prevSmaller - 1`.

```java
// LC 84 - Largest Rectangle in Histogram: Find the largest rectangle area formed by contiguous bar heights
// Time: O(n) | Space: O(n)
public int largestRectangleArea(int[] heights) {
    int n = heights.length, best = 0;
    Deque<Integer> stack = new ArrayDeque<>();      // increasing stack of indices
    for (int i = 0; i <= n; i++) {
        int curr = (i == n) ? 0 : heights[i];        // sentinel
        while (!stack.isEmpty() && heights[stack.peek()] > curr) {
            int h = heights[stack.pop()];
            int w = stack.isEmpty() ? i : i - stack.peek() - 1;
            best = Math.max(best, h * w);
        }
        stack.push(i);
    }
    return best;
}
```

**Trick**: When you pop, the **popped bar** is the limiting height of a rectangle. Its width spans
from *just after the new top of stack* to *just before `i`*.

### Variant: Maximal Rectangle in Binary Matrix (LC 85)

Build histogram per row (cumulative 1s), then run LC 84 on each row.

### Trapping Rain Water (alternative stack solution)

```java
// LC 42 - Trapping Rain Water: Compute total water trapped above an elevation map after rain
// Time: O(n) | Space: O(n)
public int trap(int[] height) {
    Deque<Integer> stack = new ArrayDeque<>();
    int water = 0;
    for (int i = 0; i < height.length; i++) {
        while (!stack.isEmpty() && height[i] > height[stack.peek()]) {
            int bottom = stack.pop();
            if (stack.isEmpty()) break;
            int dist = i - stack.peek() - 1;
            int bounded = Math.min(height[i], height[stack.peek()]) - height[bottom];
            water += dist * bounded;
        }
        stack.push(i);
    }
    return water;
}
```

> Two-pointer solution is also `O(n)` and uses `O(1)` space — see Arrays chapter.

### Practice — Histogram

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Largest Rectangle in Histogram | Hard | Amazon, MSFT, Google | [LC 84](https://leetcode.com/problems/largest-rectangle-in-histogram/) |
| 2 | Maximal Rectangle | Hard | FB, Google, Amazon | [LC 85](https://leetcode.com/problems/maximal-rectangle/) |
| 3 | Trapping Rain Water | Hard | Amazon, MSFT, Goldman | [LC 42](https://leetcode.com/problems/trapping-rain-water/) |
| 4 | Sum of Subarray Minimums | Medium | Amazon | [LC 907](https://leetcode.com/problems/sum-of-subarray-minimums/) |
| 5 | Largest Rectangle in 0/1 Matrix | Hard | Amazon | [LC 85 (variant)](https://leetcode.com/problems/maximal-rectangle/) |

---

## Topic Summary

```
"Next greater / smaller / span"  → Monotonic Stack
"Match brackets / undo / nested" → Stack of pending state
"Get min in O(1) on a stack"     → Pair stack (val, currentMin)
"Histogram rectangle"            → Increasing monotonic stack
"Postfix / Calculator"           → Operand stack + operator handling
```

**Key memory aid:** Stack stores **indices**, not values, in the monotonic pattern. With indices you can compute widths and re-index, with values alone you can't.

---

> Next: [`05-queue-deque.md`](./05-queue-deque.md) — meet the **Monotonic Deque** for sliding window max/min.


---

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


---

# 06 — Linked List

> Linked lists test **pointer discipline**. Master 3 tricks (dummy node, slow/fast, in-place reverse)
> and you can solve almost any linked-list interview question.

## Patterns Covered

1. [Pointer Techniques](#1-pointer-techniques)
   - 1.1 Dummy / Sentinel Node
   - 1.2 Slow & Fast (Floyd's Cycle Detection)
   - 1.3 Multiple Pointers (gap of K)
2. [Reversal](#2-reversal)
   - 2.1 Iterative
   - 2.2 Recursive
   - 2.3 Reverse in K-groups
3. [Merge Lists](#3-merge-lists)

---

## Java Linked List Definition

```java
class ListNode {
    int val;
    ListNode next;
    ListNode() {}
    ListNode(int v) { val = v; }
    ListNode(int v, ListNode n) { val = v; next = n; }
}
```

**Drawing on paper helps a LOT** — when in doubt, sketch the boxes and arrows. Always remember to
re-wire **both** the new pointer and (when needed) the old pointer to `null` to prevent cycles.

---

## 1. Pointer Techniques

### 1.1 Dummy / Sentinel Node

Add a fake node before the head so you don't special-case operations on the actual head.

**Why?** Without a dummy, `head` deletion / insertion needs special code. With a dummy, the head
is just like any other node.

```java
// LC 203 - Remove Linked List Elements: Remove all nodes whose value equals the given target
// Time: O(L) | Space: O(1)
public ListNode removeElements(ListNode head, int val) {
    ListNode dummy = new ListNode(0, head);
    ListNode prev = dummy;
    while (prev.next != null) {
        if (prev.next.val == val) prev.next = prev.next.next;
        else prev = prev.next;
    }
    return dummy.next;
}
```

```java
// LC 19 - Remove Nth Node From End: Delete the n-th node from the end of a singly linked list in one pass
// Time: O(L) | Space: O(1)
public ListNode removeNthFromEnd(ListNode head, int n) {
    ListNode dummy = new ListNode(0, head);
    ListNode fast = dummy, slow = dummy;
    for (int i = 0; i < n; i++) fast = fast.next;       // gap of n
    while (fast.next != null) { fast = fast.next; slow = slow.next; }
    slow.next = slow.next.next;
    return dummy.next;
}
```

**Mnemonic**: *"If you might delete the head, you need a dummy."*

### 1.2 Slow & Fast (Floyd's Tortoise and Hare)

Two pointers; one moves 1 step, the other moves 2 steps. Used for:

- **Detect cycle** (LC 141)
- **Find cycle start** (LC 142)
- **Find middle** (LC 876)
- **Find Nth from end** (LC 19, see above)
- **Palindrome check** (LC 234)

#### Detect Cycle

```java
// LC 141 - Linked List Cycle: Detect whether a singly linked list contains a cycle
// Time: O(L) | Space: O(1)
public boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```

#### Find Cycle Start

```java
// LC 142 - Linked List Cycle II: Return the node where the cycle begins, or null if no cycle exists
// Time: O(L) | Space: O(1)
public ListNode detectCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {                    // meeting point
            ListNode p = head;
            while (p != slow) { p = p.next; slow = slow.next; }
            return p;
        }
    }
    return null;
}
```

**Why does Floyd work for cycle start?** Distance from head to cycle-start = distance from
meeting point to cycle-start (going around). It's a beautiful math result; memorize the pattern.

#### Find Middle

```java
// LC 876 - Middle of the Linked List: Return the middle node (second middle if length is even)
// Time: O(L) | Space: O(1)
public ListNode middleNode(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;     // even-length list returns the SECOND middle
}
```

> If you want the *first* middle for even-length, use `while (fast.next != null && fast.next.next != null)`.

#### Palindrome Check (LC 234)

1. Find middle.
2. Reverse second half.
3. Compare halves node-by-node.

```java
// LC 234 - Palindrome Linked List: Check whether a singly linked list reads the same forwards and backwards
// Time: O(L) | Space: O(1)
public boolean isPalindrome(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
    ListNode rev = reverse(slow);
    while (rev != null) {
        if (head.val != rev.val) return false;
        head = head.next; rev = rev.next;
    }
    return true;
}
private ListNode reverse(ListNode h) {
    ListNode prev = null;
    while (h != null) { ListNode nxt = h.next; h.next = prev; prev = h; h = nxt; }
    return prev;
}
```

### 1.3 Multiple Pointers (Gap of K)

```java
// LC 19 - Remove Nth from end (already shown above)
// Also useful for "Kth from end" type queries.
```

### Practice — Pointer Techniques

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Linked List Cycle | Easy | Amazon, MSFT, JP Morgan | [LC 141](https://leetcode.com/problems/linked-list-cycle/) |
| 2 | Linked List Cycle II | Medium | Amazon, MSFT | [LC 142](https://leetcode.com/problems/linked-list-cycle-ii/) |
| 3 | Middle of the Linked List | Easy | Amazon, FB | [LC 876](https://leetcode.com/problems/middle-of-the-linked-list/) |
| 4 | Remove Nth Node From End | Medium | MSFT, Amazon | [LC 19](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) |
| 5 | Remove Linked List Elements | Easy | Bloomberg | [LC 203](https://leetcode.com/problems/remove-linked-list-elements/) |
| 6 | Palindrome Linked List | Easy | Amazon, MSFT, FB | [LC 234](https://leetcode.com/problems/palindrome-linked-list/) |
| 7 | Intersection of Two Linked Lists | Easy | Amazon, MSFT | [LC 160](https://leetcode.com/problems/intersection-of-two-linked-lists/) |
| 8 | Happy Number | Easy | Amazon, JP Morgan | [LC 202](https://leetcode.com/problems/happy-number/) |

---

## 2. Reversal

### 2.1 Iterative — the canonical 3-pointer dance

```java
// LC 206 - Reverse Linked List (Iterative): Reverse a singly linked list in place using the 3-pointer dance
// Time: O(L) | Space: O(1)
public ListNode reverseList(ListNode head) {
    ListNode prev = null, curr = head;
    while (curr != null) {
        ListNode next = curr.next;     // save
        curr.next = prev;              // reverse
        prev = curr;                   // advance prev
        curr = next;                   // advance curr
    }
    return prev;                       // new head
}
```

**Mnemonic** (4 steps, in order): **save → reverse → advance prev → advance curr**.

### 2.2 Recursive

```java
// LC 206 - Reverse Linked List (Recursive): Reverse a singly linked list using recursion
// Time: O(L) | Space: O(L) recursion stack
public ListNode reverseListRec(ListNode head) {
    if (head == null || head.next == null) return head;
    ListNode rest = reverseListRec(head.next);
    head.next.next = head;       // reverse the connection
    head.next = null;            // critical to terminate properly
    return rest;
}
```

### 2.3 Reverse Sub-list (m..n) — LC 92

```java
// LC 92 - Reverse Linked List II: Reverse the sub-list between positions m and n in one pass
// Time: O(L) | Space: O(1)
public ListNode reverseBetween(ListNode head, int m, int n) {
    ListNode dummy = new ListNode(0, head), prev = dummy;
    for (int i = 1; i < m; i++) prev = prev.next;
    ListNode curr = prev.next;
    for (int i = 0; i < n - m; i++) {
        ListNode next = curr.next;
        curr.next = next.next;
        next.next = prev.next;
        prev.next = next;
    }
    return dummy.next;
}
```

### 2.4 Reverse Nodes in K-Group — LC 25

```java
// LC 25 - Reverse Nodes in K-Group: Reverse every k consecutive nodes; leave the trailing < k nodes as-is
// Time: O(L) | Space: O(L/k) recursion stack
public ListNode reverseKGroup(ListNode head, int k) {
    // 1. count
    ListNode node = head;
    for (int i = 0; i < k; i++) {
        if (node == null) return head;     // < k nodes left, leave as is
        node = node.next;
    }
    // 2. reverse first k
    ListNode prev = null, curr = head;
    for (int i = 0; i < k; i++) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    // 3. recurse on the rest
    head.next = reverseKGroup(curr, k);
    return prev;
}
```

**Trick**: For partial reversal, the **trick is `dummy + prev` plus repeatedly inserting the
next node right after `prev`** — you don't have to actually swap pointers around.

### Practice — Reversal

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Reverse Linked List | Easy | Amazon, MSFT, Apple, JP Morgan | [LC 206](https://leetcode.com/problems/reverse-linked-list/) |
| 2 | Reverse Linked List II | Medium | MSFT, FB | [LC 92](https://leetcode.com/problems/reverse-linked-list-ii/) |
| 3 | Reverse Nodes in k-Group | Hard | FB, MSFT, Amazon | [LC 25](https://leetcode.com/problems/reverse-nodes-in-k-group/) |
| 4 | Swap Nodes in Pairs | Medium | MSFT, Amazon | [LC 24](https://leetcode.com/problems/swap-nodes-in-pairs/) |
| 5 | Rotate List | Medium | Amazon, LinkedIn | [LC 61](https://leetcode.com/problems/rotate-list/) |
| 6 | Odd Even Linked List | Medium | Amazon, Bloomberg | [LC 328](https://leetcode.com/problems/odd-even-linked-list/) |
| 7 | Reorder List | Medium | Amazon, MSFT | [LC 143](https://leetcode.com/problems/reorder-list/) |

---

## 3. Merge Lists

### 3.1 Merge Two Sorted Lists

```java
// LC 21 - Merge Two Sorted Lists: Splice two ascending sorted linked lists into a single sorted list
// Time: O(L1 + L2) | Space: O(1)
public ListNode mergeTwoLists(ListNode a, ListNode b) {
    ListNode dummy = new ListNode(0), tail = dummy;
    while (a != null && b != null) {
        if (a.val <= b.val) { tail.next = a; a = a.next; }
        else                 { tail.next = b; b = b.next; }
        tail = tail.next;
    }
    tail.next = (a != null) ? a : b;
    return dummy.next;
}
```

### 3.2 Merge K Sorted Lists (Heap)

```java
// LC 23 - Merge K Sorted Lists: Merge k ascending sorted linked lists into one using a min-heap of heads
// Time: O(N log k) where N = total nodes | Space: O(k)
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>((x, y) -> x.val - y.val);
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

Time: `O(N log k)` where N = total nodes, k = number of lists.

### 3.3 Add Two Numbers (digits in linked list)

```java
// LC 2 - Add Two Numbers: Sum two non-negative integers stored as reverse-order digit linked lists
// Time: O(max(L1, L2)) | Space: O(max(L1, L2))
public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0), tail = dummy;
    int carry = 0;
    while (l1 != null || l2 != null || carry > 0) {
        int sum = carry;
        if (l1 != null) { sum += l1.val; l1 = l1.next; }
        if (l2 != null) { sum += l2.val; l2 = l2.next; }
        carry = sum / 10;
        tail.next = new ListNode(sum % 10);
        tail = tail.next;
    }
    return dummy.next;
}
```

### 3.4 Sort List (Merge Sort on linked list — `O(n log n)` time, `O(log n)` space)

```java
// LC 148 - Sort List: Sort a singly linked list in O(n log n) using top-down merge sort
// Time: O(n log n) | Space: O(log n) recursion stack
public ListNode sortList(ListNode head) {
    if (head == null || head.next == null) return head;
    ListNode mid = getMid(head);
    ListNode right = mid.next;
    mid.next = null;
    return merge(sortList(head), sortList(right));
}
private ListNode getMid(ListNode h) {
    ListNode slow = h, fast = h.next;
    while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
    return slow;
}
private ListNode merge(ListNode a, ListNode b) {
    ListNode dummy = new ListNode(0), tail = dummy;
    while (a != null && b != null) {
        if (a.val <= b.val) { tail.next = a; a = a.next; }
        else                 { tail.next = b; b = b.next; }
        tail = tail.next;
    }
    tail.next = (a != null) ? a : b;
    return dummy.next;
}
```

### Practice — Merge

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Merge Two Sorted Lists | Easy | Amazon, MSFT, JP Morgan | [LC 21](https://leetcode.com/problems/merge-two-sorted-lists/) |
| 2 | Merge k Sorted Lists | Hard | Amazon, MSFT, FB | [LC 23](https://leetcode.com/problems/merge-k-sorted-lists/) |
| 3 | Add Two Numbers | Medium | Amazon, MSFT, Bloomberg | [LC 2](https://leetcode.com/problems/add-two-numbers/) |
| 4 | Add Two Numbers II | Medium | MSFT | [LC 445](https://leetcode.com/problems/add-two-numbers-ii/) |
| 5 | Sort List | Medium | Amazon, FB, MSFT | [LC 148](https://leetcode.com/problems/sort-list/) |
| 6 | Insertion Sort List | Medium | MSFT | [LC 147](https://leetcode.com/problems/insertion-sort-list/) |
| 7 | Partition List | Medium | MSFT | [LC 86](https://leetcode.com/problems/partition-list/) |
| 8 | Copy List with Random Pointer | Medium | Amazon, MSFT, JP Morgan | [LC 138](https://leetcode.com/problems/copy-list-with-random-pointer/) |
| 9 | Flatten a Multilevel Doubly Linked List | Medium | Amazon, FB | [LC 430](https://leetcode.com/problems/flatten-a-multilevel-doubly-linked-list/) |

---

## Topic Summary

```
"Maybe delete head"               → Dummy node
"Cycle?" / "find middle"          → Slow + Fast
"Reverse"                         → save → reverse → advance prev → advance curr
"Reverse a sub-list"              → dummy + repeatedly insert AFTER prev
"Merge K sorted streams"          → Min-Heap
"Sort linked list in O(n log n)"  → Merge Sort (split with slow/fast)
```

**Three things that always trip people up:**
1. Forgetting to **null-terminate** the new tail after a partial reversal → creates a cycle.
2. Off-by-one on `slow/fast` → use a small example to verify.
3. Not using a dummy when the head can change → uglier code, more bugs.

---

> Next: [`07-trees.md`](./07-trees.md) — and meet recursion's natural home.


---

# 07 — Trees

> Trees show up in **every Microsoft / Amazon onsite**. The trick: most tree problems reduce to a
> recursive call on (node, leftResult, rightResult).

## Patterns Covered

1. [Tree Traversals (Inorder/Preorder/Postorder/Level-order)](#1-tree-traversals)
2. [DFS Recursion Templates](#2-dfs-recursion-templates)
3. [BFS / Level-Order](#3-bfs--level-order)
4. [Path Problems (root→leaf, any-to-any)](#4-path-problems)
5. [Tree Construction (from traversals)](#5-tree-construction)
6. [BST Operations](#6-bst-operations)
7. [Lowest Common Ancestor (LCA)](#7-lowest-common-ancestor)
8. [Tree Properties (height, balanced, diameter)](#8-tree-properties)
9. [Serialize / Deserialize](#9-serialize--deserialize)

---

## TreeNode Definition

```java
class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode() {}
    TreeNode(int v) { val = v; }
    TreeNode(int v, TreeNode l, TreeNode r) { val = v; left = l; right = r; }
}
```

---

## 1. Tree Traversals

### 1.1 Inorder (LNR) — Sorted output for BST

```java
// LC 94 - Binary Tree Inorder Traversal (Recursive): Return node values in left-root-right order
// Time: O(n) | Space: O(h) recursion stack
public List<Integer> inorder(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    inorderHelper(root, res);
    return res;
}
private void inorderHelper(TreeNode n, List<Integer> res) {
    if (n == null) return;
    inorderHelper(n.left, res);
    res.add(n.val);
    inorderHelper(n.right, res);
}
```

### 1.2 Preorder (NLR) — Used for serialization

```java
// LC 144 - Binary Tree Preorder Traversal: Return node values in root-left-right order
// Time: O(n) | Space: O(h) recursion stack
private void preorder(TreeNode n, List<Integer> res) {
    if (n == null) return;
    res.add(n.val);
    preorder(n.left, res);
    preorder(n.right, res);
}
```

### 1.3 Postorder (LRN) — Bottom-up info gathering

```java
// LC 145 - Binary Tree Postorder Traversal: Return node values in left-right-root order
// Time: O(n) | Space: O(h) recursion stack
private void postorder(TreeNode n, List<Integer> res) {
    if (n == null) return;
    postorder(n.left, res);
    postorder(n.right, res);
    res.add(n.val);
}
```

### 1.4 Iterative Inorder (with stack — must memorize)

```java
// LC 94 - Binary Tree Inorder Traversal (Iterative): Inorder using an explicit stack instead of recursion
// Time: O(n) | Space: O(h)
public List<Integer> inorderIter(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode curr = root;
    while (curr != null || !stack.isEmpty()) {
        while (curr != null) { stack.push(curr); curr = curr.left; }
        curr = stack.pop();
        res.add(curr.val);
        curr = curr.right;
    }
    return res;
}
```

### 1.5 Morris Inorder (O(1) space — interview gem)

```java
// Morris Inorder Traversal: Inorder traversal in O(1) extra space using temporary right-thread links
// Time: O(n) | Space: O(1)
public List<Integer> morrisInorder(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    TreeNode curr = root;
    while (curr != null) {
        if (curr.left == null) { res.add(curr.val); curr = curr.right; }
        else {
            TreeNode pre = curr.left;
            while (pre.right != null && pre.right != curr) pre = pre.right;
            if (pre.right == null) { pre.right = curr; curr = curr.left; }
            else { pre.right = null; res.add(curr.val); curr = curr.right; }
        }
    }
    return res;
}
```

**Mnemonic**: **InOrder** = "In the middle" = LNR. **PreOrder** = "Node first". **PostOrder** = "Node last".

### Practice — Traversals

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Binary Tree Inorder Traversal | Easy | Amazon, MSFT | [LC 94](https://leetcode.com/problems/binary-tree-inorder-traversal/) |
| 2 | Binary Tree Preorder Traversal | Easy | MSFT | [LC 144](https://leetcode.com/problems/binary-tree-preorder-traversal/) |
| 3 | Binary Tree Postorder Traversal | Easy | MSFT | [LC 145](https://leetcode.com/problems/binary-tree-postorder-traversal/) |
| 4 | Binary Tree Level Order Traversal | Medium | Amazon, FB | [LC 102](https://leetcode.com/problems/binary-tree-level-order-traversal/) |
| 5 | Binary Tree Zigzag Level Order Traversal | Medium | Amazon | [LC 103](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) |
| 6 | Vertical Order Traversal | Hard | FB, Amazon | [LC 987](https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree/) |
| 7 | Binary Tree Right Side View | Medium | Amazon, FB | [LC 199](https://leetcode.com/problems/binary-tree-right-side-view/) |

---

## 2. DFS Recursion Templates

There are **3 reusable templates** for tree DFS. Memorize them.

### Template A: Top-down (pass info downward)

```java
// LC 104 - Maximum Depth of Binary Tree (Top-Down): Pass current depth downward and take the max
// Time: O(n) | Space: O(h) recursion stack
public int maxDepth(TreeNode root) {
    return depthHelper(root, 0);
}
private int depthHelper(TreeNode n, int depth) {
    if (n == null) return depth;
    return Math.max(depthHelper(n.left, depth + 1),
                    depthHelper(n.right, depth + 1));
}
```

### Template B: Bottom-up (gather child info)

```java
// LC 104 - Maximum Depth of Binary Tree (Bottom-Up): Combine subtree depths via 1 + max(left, right)
// Time: O(n) | Space: O(h) recursion stack
public int maxDepth(TreeNode root) {
    if (root == null) return 0;
    return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
}
```

### Template C: Bottom-up + global update (diameter pattern)

```java
// LC 543 - Diameter of Binary Tree: Length (in edges) of the longest path between any two nodes
// Time: O(n) | Space: O(h) recursion stack
private int diameter = 0;

public int diameterOfBinaryTree(TreeNode root) {
    height(root);
    return diameter;
}
private int height(TreeNode n) {
    if (n == null) return 0;
    int l = height(n.left), r = height(n.right);
    diameter = Math.max(diameter, l + r);     // path THROUGH n
    return 1 + Math.max(l, r);                // height returned UP
}
```

**Trick — "Return one thing, update another":** When the answer is a global "max path" but you
need to return a per-node value (like height) to the parent, separate them:
- *Local return* = what your parent needs to compose.
- *Global update* = the running answer.

This pattern unlocks: Diameter, Max Path Sum (LC 124), Longest Univalue Path (LC 687), etc.

---

## 3. BFS / Level-Order

(Already covered in detail in Queue chapter — recap here.)

```java
// LC 102 - Binary Tree Level Order Traversal: Return node values level by level (BFS recap)
// Time: O(n) | Space: O(n)
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    if (root == null) return res;
    Queue<TreeNode> q = new ArrayDeque<>();
    q.offer(root);
    while (!q.isEmpty()) {
        int size = q.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            TreeNode n = q.poll();
            level.add(n.val);
            if (n.left != null)  q.offer(n.left);
            if (n.right != null) q.offer(n.right);
        }
        res.add(level);
    }
    return res;
}
```

---

## 4. Path Problems

### 4.1 Root-to-Leaf Has Sum

```java
// LC 112 - Path Sum: Return true if some root-to-leaf path's node values sum to the target
// Time: O(n) | Space: O(h) recursion stack
public boolean hasPathSum(TreeNode root, int target) {
    if (root == null) return false;
    if (root.left == null && root.right == null) return target == root.val;
    return hasPathSum(root.left, target - root.val) ||
           hasPathSum(root.right, target - root.val);
}
```

### 4.2 All Root-to-Leaf Paths Equal Sum

```java
// LC 113 - Path Sum II: Return every root-to-leaf path whose node values sum to the target
// Time: O(n) | Space: O(h) recursion stack
public List<List<Integer>> pathSum(TreeNode root, int target) {
    List<List<Integer>> res = new ArrayList<>();
    dfs(root, target, new ArrayList<>(), res);
    return res;
}
private void dfs(TreeNode n, int target, List<Integer> path, List<List<Integer>> res) {
    if (n == null) return;
    path.add(n.val);
    if (n.left == null && n.right == null && target == n.val) res.add(new ArrayList<>(path));
    dfs(n.left,  target - n.val, path, res);
    dfs(n.right, target - n.val, path, res);
    path.remove(path.size() - 1);    // BACKTRACK
}
```

### 4.3 Maximum Path Sum (Any node to any node)

```java
// LC 124 - Binary Tree Maximum Path Sum: Maximum sum along any path connecting any two nodes
// Time: O(n) | Space: O(h) recursion stack
private int best = Integer.MIN_VALUE;
public int maxPathSum(TreeNode root) {
    gain(root);
    return best;
}
private int gain(TreeNode n) {
    if (n == null) return 0;
    int l = Math.max(0, gain(n.left));      // ignore negative gains
    int r = Math.max(0, gain(n.right));
    best = Math.max(best, l + r + n.val);   // path THROUGH n
    return n.val + Math.max(l, r);          // path going UP must pick one side
}
```

### 4.4 Path Sum III (any-to-any downward, not necessarily root/leaf)

```java
// LC 437 - Path Sum III: Count downward paths whose values sum to target (prefix-sum hashing on tree)
// Time: O(n) | Space: O(n)
public int pathSum(TreeNode root, int target) {
    Map<Long, Integer> prefix = new HashMap<>();
    prefix.put(0L, 1);
    return dfs437(root, 0L, target, prefix);
}
private int dfs437(TreeNode n, long sum, int t, Map<Long,Integer> prefix) {
    if (n == null) return 0;
    sum += n.val;
    int count = prefix.getOrDefault(sum - t, 0);
    prefix.merge(sum, 1, Integer::sum);
    count += dfs437(n.left,  sum, t, prefix);
    count += dfs437(n.right, sum, t, prefix);
    prefix.merge(sum, -1, Integer::sum);    // backtrack
    return count;
}
```

### Practice — Paths

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Path Sum | Easy | Amazon, MSFT | [LC 112](https://leetcode.com/problems/path-sum/) |
| 2 | Path Sum II | Medium | Amazon | [LC 113](https://leetcode.com/problems/path-sum-ii/) |
| 3 | Path Sum III | Medium | Amazon, Quora | [LC 437](https://leetcode.com/problems/path-sum-iii/) |
| 4 | Sum Root to Leaf Numbers | Medium | Amazon, FB | [LC 129](https://leetcode.com/problems/sum-root-to-leaf-numbers/) |
| 5 | Binary Tree Paths | Easy | FB, Apple | [LC 257](https://leetcode.com/problems/binary-tree-paths/) |
| 6 | Maximum Path Sum | Hard | Amazon, MSFT, FB | [LC 124](https://leetcode.com/problems/binary-tree-maximum-path-sum/) |
| 7 | Diameter of Binary Tree | Easy | FB, Google, Amazon | [LC 543](https://leetcode.com/problems/diameter-of-binary-tree/) |
| 8 | Longest Univalue Path | Medium | Google | [LC 687](https://leetcode.com/problems/longest-univalue-path/) |

---

## 5. Tree Construction

### 5.1 Build Tree from Preorder + Inorder

```java
// LC 105 - Construct Binary Tree from Preorder and Inorder: Rebuild the unique tree from its traversals
// Time: O(n) | Space: O(n)
public TreeNode buildTree(int[] preorder, int[] inorder) {
    Map<Integer,Integer> pos = new HashMap<>();
    for (int i = 0; i < inorder.length; i++) pos.put(inorder[i], i);
    return build(preorder, 0, preorder.length - 1, 0, inorder.length - 1, pos);
}
private TreeNode build(int[] pre, int pl, int pr, int il, int ir, Map<Integer,Integer> pos) {
    if (pl > pr) return null;
    TreeNode root = new TreeNode(pre[pl]);
    int mid = pos.get(pre[pl]);
    int leftSize = mid - il;
    root.left  = build(pre, pl + 1, pl + leftSize, il, mid - 1, pos);
    root.right = build(pre, pl + leftSize + 1, pr, mid + 1, ir, pos);
    return root;
}
```

**Mnemonic**:
- *Preorder gives you the root* (first element of each segment).
- *Inorder tells you what's left vs right* (split by root position).

### 5.2 Build Tree from Inorder + Postorder

Same idea — the *last* element of postorder segment is the root.

### Practice — Construction

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Construct from Preorder + Inorder | Medium | Amazon, MSFT, Bloomberg | [LC 105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) |
| 2 | Construct from Inorder + Postorder | Medium | MSFT | [LC 106](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal/) |
| 3 | Construct BST from Preorder | Medium | Amazon | [LC 1008](https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal/) |
| 4 | Convert Sorted Array to BST | Easy | Amazon, MSFT | [LC 108](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/) |
| 5 | Convert Sorted List to BST | Medium | Amazon | [LC 109](https://leetcode.com/problems/convert-sorted-list-to-binary-search-tree/) |

---

## 6. BST Operations

A BST satisfies: `left.val < node.val < right.val` for every node.

### 6.1 Search / Insert / Delete

```java
// BST Search / Insert / Delete: Standard binary search tree operations preserving BST invariants
// Time: O(h) per op (O(log n) balanced, O(n) skewed) | Space: O(h) recursion
public TreeNode search(TreeNode root, int t) {
    while (root != null && root.val != t) root = (t < root.val) ? root.left : root.right;
    return root;
}

public TreeNode insert(TreeNode root, int v) {
    if (root == null) return new TreeNode(v);
    if (v < root.val) root.left  = insert(root.left,  v);
    else              root.right = insert(root.right, v);
    return root;
}

// LC 450 - Delete Node in BST
public TreeNode deleteNode(TreeNode root, int key) {
    if (root == null) return null;
    if (key < root.val) { root.left = deleteNode(root.left, key); }
    else if (key > root.val) { root.right = deleteNode(root.right, key); }
    else {
        if (root.left == null) return root.right;
        if (root.right == null) return root.left;
        TreeNode succ = root.right;
        while (succ.left != null) succ = succ.left;       // inorder successor
        root.val = succ.val;
        root.right = deleteNode(root.right, succ.val);
    }
    return root;
}
```

### 6.2 Validate BST

```java
// LC 98 - Validate Binary Search Tree: Verify every node's value lies within its inherited (lo, hi) range
// Time: O(n) | Space: O(h)
public boolean isValidBST(TreeNode root) {
    return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
}
private boolean validate(TreeNode n, long lo, long hi) {
    if (n == null) return true;
    if (n.val <= lo || n.val >= hi) return false;
    return validate(n.left, lo, n.val) && validate(n.right, n.val, hi);
}
```

**Trick**: Pass **range** (lo, hi) downward, not "compare with parent". Each subtree shrinks the legal range.

### 6.3 Kth Smallest in BST

Inorder traversal yields sorted; stop at the kth.

```java
// LC 230 - Kth Smallest Element in a BST: Return the kth smallest value via iterative inorder traversal
// Time: O(h + k) | Space: O(h)
public int kthSmallest(TreeNode root, int k) {
    Deque<TreeNode> stack = new ArrayDeque<>();
    while (root != null || !stack.isEmpty()) {
        while (root != null) { stack.push(root); root = root.left; }
        root = stack.pop();
        if (--k == 0) return root.val;
        root = root.right;
    }
    return -1;
}
```

### Practice — BST

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Validate Binary Search Tree | Medium | Amazon, MSFT, FB, JP Morgan | [LC 98](https://leetcode.com/problems/validate-binary-search-tree/) |
| 2 | Search in a BST | Easy | Amazon | [LC 700](https://leetcode.com/problems/search-in-a-binary-search-tree/) |
| 3 | Insert into a BST | Medium | MSFT | [LC 701](https://leetcode.com/problems/insert-into-a-binary-search-tree/) |
| 4 | Delete Node in a BST | Medium | Amazon | [LC 450](https://leetcode.com/problems/delete-node-in-a-bst/) |
| 5 | Kth Smallest Element in a BST | Medium | Amazon, FB | [LC 230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) |
| 6 | Lowest Common Ancestor of BST | Easy | Amazon, FB, LinkedIn | [LC 235](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) |
| 7 | Range Sum of BST | Easy | FB, Amazon | [LC 938](https://leetcode.com/problems/range-sum-of-bst/) |
| 8 | Recover Binary Search Tree | Medium | Amazon | [LC 99](https://leetcode.com/problems/recover-binary-search-tree/) |

---

## 7. Lowest Common Ancestor

### 7.1 LCA in Binary Tree

```java
// LC 236 - Lowest Common Ancestor of a Binary Tree: Find the deepest node that is an ancestor of both p and q
// Time: O(n) | Space: O(h)
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    TreeNode l = lowestCommonAncestor(root.left,  p, q);
    TreeNode r = lowestCommonAncestor(root.right, p, q);
    if (l != null && r != null) return root;          // p, q split here
    return (l != null) ? l : r;
}
```

**Mnemonic**: *"If both children find something, I'm the LCA. Otherwise propagate the only one I found."*

### 7.2 LCA in BST (faster — use BST property)

```java
// LC 235 - Lowest Common Ancestor of a BST: Walk down using BST ordering until p and q split sides
// Time: O(h) | Space: O(1)
public TreeNode lcaBST(TreeNode root, TreeNode p, TreeNode q) {
    while (root != null) {
        if (p.val < root.val && q.val < root.val) root = root.left;
        else if (p.val > root.val && q.val > root.val) root = root.right;
        else return root;
    }
    return null;
}
```

### Practice — LCA

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | LCA of a Binary Tree | Medium | FB, Amazon, MSFT | [LC 236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) |
| 2 | LCA of a BST | Easy | LinkedIn, FB, Amazon | [LC 235](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) |
| 3 | LCA of Deepest Leaves | Medium | Amazon | [LC 1123](https://leetcode.com/problems/lowest-common-ancestor-of-deepest-leaves/) |

---

## 8. Tree Properties

### 8.1 Height, Balanced, Symmetric

```java
// Tree Height + LC 110 Balanced Binary Tree: Compute tree height; check no two subtrees differ in height by > 1
// Time: O(n) | Space: O(h)
public int height(TreeNode n) {
    return n == null ? 0 : 1 + Math.max(height(n.left), height(n.right));
}

// LC 110 - Balanced Binary Tree (heights differ by at most 1 at every node)
public boolean isBalanced(TreeNode root) {
    return check(root) != -1;
}
private int check(TreeNode n) {
    if (n == null) return 0;
    int l = check(n.left); if (l == -1) return -1;
    int r = check(n.right); if (r == -1) return -1;
    if (Math.abs(l - r) > 1) return -1;
    return 1 + Math.max(l, r);
}
```

**Trick**: Use a sentinel return value (`-1`) to short-circuit.

### 8.2 Symmetric Tree

```java
// LC 101 - Symmetric Tree: Check whether a binary tree is a mirror image of itself around its center
// Time: O(n) | Space: O(h)
public boolean isSymmetric(TreeNode root) {
    return root == null || mirror(root.left, root.right);
}
private boolean mirror(TreeNode a, TreeNode b) {
    if (a == null && b == null) return true;
    if (a == null || b == null) return false;
    return a.val == b.val && mirror(a.left, b.right) && mirror(a.right, b.left);
}
```

### 8.3 Diameter (already shown in Template C above)

### Practice — Properties

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Maximum Depth of Binary Tree | Easy | Amazon, MSFT | [LC 104](https://leetcode.com/problems/maximum-depth-of-binary-tree/) |
| 2 | Balanced Binary Tree | Easy | Amazon | [LC 110](https://leetcode.com/problems/balanced-binary-tree/) |
| 3 | Symmetric Tree | Easy | Amazon, MSFT, JP Morgan | [LC 101](https://leetcode.com/problems/symmetric-tree/) |
| 4 | Same Tree | Easy | Amazon | [LC 100](https://leetcode.com/problems/same-tree/) |
| 5 | Subtree of Another Tree | Easy | Amazon, FB | [LC 572](https://leetcode.com/problems/subtree-of-another-tree/) |
| 6 | Invert Binary Tree | Easy | Amazon, MSFT, Google | [LC 226](https://leetcode.com/problems/invert-binary-tree/) |
| 7 | Count Complete Tree Nodes | Medium | FB, Google | [LC 222](https://leetcode.com/problems/count-complete-tree-nodes/) |

---

## 9. Serialize / Deserialize

```java
// LC 297 - Serialize and Deserialize Binary Tree: Convert a tree to/from a string (preorder + null markers)
// Time: O(n) per op | Space: O(n)
public class Codec {
    private static final String NULL = "#", SEP = ",";

    public String serialize(TreeNode root) {
        StringBuilder sb = new StringBuilder();
        ser(root, sb);
        return sb.toString();
    }
    private void ser(TreeNode n, StringBuilder sb) {
        if (n == null) { sb.append(NULL).append(SEP); return; }
        sb.append(n.val).append(SEP);
        ser(n.left, sb);
        ser(n.right, sb);
    }
    public TreeNode deserialize(String data) {
        Deque<String> q = new ArrayDeque<>(Arrays.asList(data.split(SEP)));
        return des(q);
    }
    private TreeNode des(Deque<String> q) {
        String v = q.poll();
        if (NULL.equals(v)) return null;
        TreeNode n = new TreeNode(Integer.parseInt(v));
        n.left  = des(q);
        n.right = des(q);
        return n;
    }
}
```

### Practice — Serialize

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Serialize and Deserialize Binary Tree | Hard | Amazon, MSFT, FB, LinkedIn | [LC 297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) |
| 2 | Serialize and Deserialize BST | Medium | LinkedIn | [LC 449](https://leetcode.com/problems/serialize-and-deserialize-bst/) |
| 3 | Find Duplicate Subtrees | Medium | Google, Bloomberg | [LC 652](https://leetcode.com/problems/find-duplicate-subtrees/) |

---

## Topic Summary

```
"Recurse on (left, right) and combine"  → DFS Bottom-Up
"Pass info downward"                    → DFS Top-Down + parameter
"Track max path through any node"       → "return one, update another"
"Need rangeBounds (a < node < b)"       → BST validation pattern
"Find LCA"                              → Recurse, return non-null subtree
"Level-by-level"                        → BFS + snapshot q.size()
"Reconstruct tree"                      → Pre/Post = root identifier; In = split point
"BST sorted output / Kth smallest"      → Inorder traversal
```

**Key memory aid:** Whenever stuck on a tree problem, ask:
> *"What does my left subtree need to tell me, and what does my right subtree need to tell me?"*
> Then code the helper function that returns exactly that.

---

> Next: [`08-recursion.md`](./08-recursion.md) — the engine behind trees, DP, and backtracking.


---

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


---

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


---

# 10 — Graphs

> Graphs are the **densest** topic on this list. The good news: 90% of graph problems boil down to
> **DFS, BFS, Union-Find, Topological Sort, or Dijkstra**. Master those five and you're set.

## Patterns Covered

1. [Graph Representations](#1-graph-representations)
2. [DFS — Depth-First Search](#2-dfs)
3. [BFS — Breadth-First Search](#3-bfs)
4. [Topological Sort](#4-topological-sort)
5. [Union-Find (Disjoint Set Union)](#5-union-find)
6. [Shortest Path](#6-shortest-path)
   - 6.1 Dijkstra (non-negative weights)
   - 6.2 Bellman-Ford (handles negative weights, detects neg cycles)
   - 6.3 Floyd-Warshall (all pairs)
   - 6.4 0-1 BFS (Deque)
7. [Minimum Spanning Tree](#7-minimum-spanning-tree)
   - 7.1 Kruskal (Union-Find)
   - 7.2 Prim (Heap)
8. [Cycle Detection](#8-cycle-detection)
9. [Connected Components / Bipartite Check](#9-connected-components--bipartite)

---

## 1. Graph Representations

### Adjacency List (most common)

```java
// Adjacency List: Standard sparse-graph representation; each vertex stores a list of neighbors
// Space: O(V + E) | Build: O(V + E)
int n = 5;
List<List<Integer>> adj = new ArrayList<>();
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
adj.get(u).add(v);
adj.get(v).add(u);     // undirected
```

### Weighted Adjacency List

```java
// Weighted Adjacency List: Each entry stores {neighbor, weight} — used by Dijkstra/Bellman-Ford/Prim
// Space: O(V + E) | Build: O(V + E)
List<List<int[]>> adj = new ArrayList<>();      // each entry: {neighbor, weight}
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
adj.get(u).add(new int[]{v, w});
```

### Adjacency Matrix

```java
// Adjacency Matrix: Dense representation where g[u][v] is the edge weight (or sentinel for none)
// Space: O(V^2) | Edge query: O(1)
int[][] g = new int[n][n];     // g[u][v] = weight (or 0/Integer.MAX_VALUE)
```

**Rule of thumb:** Use a list for sparse graphs, a matrix only when `n ≤ ~500`.

---

## 2. DFS

### 2.1 DFS Template (Recursive)

```java
// DFS (Recursive Template): Visit u, mark it, then recurse into every unvisited neighbor
// Time: O(V + E) | Space: O(V) recursion stack
public void dfs(int u, List<List<Integer>> adj, boolean[] visited) {
    visited[u] = true;
    for (int v : adj.get(u)) {
        if (!visited[v]) dfs(v, adj, visited);
    }
}
```

### 2.2 DFS on Grid (4-directional)

```java
// LC 200 - Number of Islands: Count groups of connected '1' cells in a grid (4-directional)
// Time: O(m * n) | Space: O(m * n) recursion worst case
private static final int[][] DIRS = {{-1,0},{1,0},{0,-1},{0,1}};

public int numIslands(char[][] grid) {
    int count = 0, m = grid.length, n = grid[0].length;
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (grid[i][j] == '1') {
                count++;
                dfsGrid(grid, i, j);
            }
    return count;
}
private void dfsGrid(char[][] g, int r, int c) {
    if (r < 0 || r >= g.length || c < 0 || c >= g[0].length || g[r][c] != '1') return;
    g[r][c] = '0';                       // mark visited (in place)
    for (int[] d : DIRS) dfsGrid(g, r + d[0], c + d[1]);
}
```

**Mnemonic — "DFS = recursion + visited[]"**. Always check visited BEFORE recursing.

### 2.3 DFS Iterative (when recursion depth might overflow)

```java
// DFS (Iterative): Stack-based traversal; useful when recursion depth could blow the call stack
// Time: O(V + E) | Space: O(V)
public void dfsIter(int start, List<List<Integer>> adj, boolean[] visited) {
    Deque<Integer> stack = new ArrayDeque<>();
    stack.push(start);
    while (!stack.isEmpty()) {
        int u = stack.pop();
        if (visited[u]) continue;
        visited[u] = true;
        for (int v : adj.get(u)) if (!visited[v]) stack.push(v);
    }
}
```

### Practice — DFS

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Number of Islands | Medium | Amazon, FB, MSFT | [LC 200](https://leetcode.com/problems/number-of-islands/) |
| 2 | Max Area of Island | Medium | Amazon, FB | [LC 695](https://leetcode.com/problems/max-area-of-island/) |
| 3 | Flood Fill | Easy | Amazon | [LC 733](https://leetcode.com/problems/flood-fill/) |
| 4 | Pacific Atlantic Water Flow | Medium | Google, Amazon | [LC 417](https://leetcode.com/problems/pacific-atlantic-water-flow/) |
| 5 | Surrounded Regions | Medium | Amazon, Google | [LC 130](https://leetcode.com/problems/surrounded-regions/) |
| 6 | Clone Graph | Medium | Amazon, FB, MSFT | [LC 133](https://leetcode.com/problems/clone-graph/) |
| 7 | Number of Connected Components | Medium | Amazon | [LC 323](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) |
| 8 | Word Search | Medium | Amazon, MSFT | [LC 79](https://leetcode.com/problems/word-search/) |

---

## 3. BFS

### 3.1 BFS Template (Queue)

```java
// BFS (Template): Level-by-level traversal using a queue; mark visited on enqueue
// Time: O(V + E) | Space: O(V)
public void bfs(int start, List<List<Integer>> adj, int n) {
    boolean[] visited = new boolean[n];
    Queue<Integer> q = new ArrayDeque<>();
    q.offer(start);
    visited[start] = true;
    while (!q.isEmpty()) {
        int u = q.poll();
        for (int v : adj.get(u)) {
            if (!visited[v]) {
                visited[v] = true;
                q.offer(v);
            }
        }
    }
}
```

### 3.2 BFS Shortest Path on Unweighted Graph

```java
// BFS Shortest Path (Unweighted): Minimum number of edges from src to dst in an unweighted graph
// Time: O(V + E) | Space: O(V + E)
public int shortestPath(int n, int[][] edges, int src, int dst) {
    List<List<Integer>> adj = buildGraph(n, edges);
    int[] dist = new int[n];
    Arrays.fill(dist, -1);
    dist[src] = 0;
    Queue<Integer> q = new ArrayDeque<>();
    q.offer(src);
    while (!q.isEmpty()) {
        int u = q.poll();
        if (u == dst) return dist[u];
        for (int v : adj.get(u)) {
            if (dist[v] == -1) {
                dist[v] = dist[u] + 1;
                q.offer(v);
            }
        }
    }
    return -1;
}
private List<List<Integer>> buildGraph(int n, int[][] edges) {
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) { adj.get(e[0]).add(e[1]); adj.get(e[1]).add(e[0]); }
    return adj;
}
```

### 3.3 Multi-source BFS

Useful when the answer is "shortest distance from each cell to **any** source".

```java
// LC 542 - 01 Matrix: For each cell, return its distance to the nearest 0 (multi-source BFS from all zeros)
// Time: O(m * n) | Space: O(m * n)
public int[][] updateMatrix(int[][] mat) {
    int m = mat.length, n = mat[0].length;
    int[][] dist = new int[m][n];
    Queue<int[]> q = new ArrayDeque<>();
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (mat[i][j] == 0) q.offer(new int[]{i, j});
            else dist[i][j] = Integer.MAX_VALUE;

    while (!q.isEmpty()) {
        int[] cur = q.poll();
        for (int[] d : DIRS) {
            int r = cur[0] + d[0], c = cur[1] + d[1];
            if (r < 0 || r >= m || c < 0 || c >= n) continue;
            if (dist[r][c] > dist[cur[0]][cur[1]] + 1) {
                dist[r][c] = dist[cur[0]][cur[1]] + 1;
                q.offer(new int[]{r, c});
            }
        }
    }
    return dist;
}
```

**Mnemonic**: *"Push **all sources** at the start, then BFS as usual."*

### Practice — BFS

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Rotting Oranges | Medium | Amazon, MSFT, Salesforce | [LC 994](https://leetcode.com/problems/rotting-oranges/) |
| 2 | Walls and Gates | Medium | Google, FB | [LC 286](https://leetcode.com/problems/walls-and-gates/) |
| 3 | 01 Matrix | Medium | Amazon, Google | [LC 542](https://leetcode.com/problems/01-matrix/) |
| 4 | Word Ladder | Hard | Amazon, FB | [LC 127](https://leetcode.com/problems/word-ladder/) |
| 5 | Open the Lock | Medium | Google | [LC 752](https://leetcode.com/problems/open-the-lock/) |
| 6 | Shortest Path in Binary Matrix | Medium | Amazon | [LC 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix/) |
| 7 | Snakes and Ladders | Medium | Amazon | [LC 909](https://leetcode.com/problems/snakes-and-ladders/) |
| 8 | Bus Routes | Hard | Google | [LC 815](https://leetcode.com/problems/bus-routes/) |

---

## 4. Topological Sort

### Concept

A linear ordering of vertices in a **DAG** such that for every directed edge `u → v`, `u` appears before `v`.

Two equivalent algorithms:
- **Kahn's (BFS)** — repeatedly remove zero-indegree nodes.
- **DFS + post-order reverse** — finish times in reverse give topo order.

### Kahn's Algorithm (preferred — also detects cycles)

```java
// LC 207 - Course Schedule: Return true if all n courses can be finished given prerequisite pairs (no cycle)
// Time: O(V + E) | Space: O(V + E)
public boolean canFinish(int n, int[][] pre) {
    List<List<Integer>> adj = new ArrayList<>();
    int[] indeg = new int[n];
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] p : pre) { adj.get(p[1]).add(p[0]); indeg[p[0]]++; }

    Queue<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (indeg[i] == 0) q.offer(i);

    int taken = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        taken++;
        for (int v : adj.get(u)) if (--indeg[v] == 0) q.offer(v);
    }
    return taken == n;
}
```

```java
// LC 210 - Course Schedule II: Return any valid course order satisfying the prerequisites, or [] if impossible
// Time: O(V + E) | Space: O(V + E)
public int[] findOrder(int n, int[][] pre) {
    List<List<Integer>> adj = new ArrayList<>();
    int[] indeg = new int[n];
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] p : pre) { adj.get(p[1]).add(p[0]); indeg[p[0]]++; }

    Queue<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (indeg[i] == 0) q.offer(i);

    int[] order = new int[n];
    int idx = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        order[idx++] = u;
        for (int v : adj.get(u)) if (--indeg[v] == 0) q.offer(v);
    }
    return idx == n ? order : new int[0];
}
```

**Mnemonic**: *"Take whoever has no prerequisites, repeat."* If you can't take all → cycle.

### Practice — Topological Sort

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Course Schedule | Medium | Amazon, FB, Google | [LC 207](https://leetcode.com/problems/course-schedule/) |
| 2 | Course Schedule II | Medium | Amazon, FB, MSFT | [LC 210](https://leetcode.com/problems/course-schedule-ii/) |
| 3 | Alien Dictionary | Hard | Amazon, FB, Google | [LC 269](https://leetcode.com/problems/alien-dictionary/) |
| 4 | Minimum Height Trees | Medium | Amazon | [LC 310](https://leetcode.com/problems/minimum-height-trees/) |
| 5 | Sequence Reconstruction | Medium | Google | [LC 444](https://leetcode.com/problems/sequence-reconstruction/) |
| 6 | Parallel Courses | Medium | Amazon | [LC 1136](https://leetcode.com/problems/parallel-courses/) |
| 7 | Find Eventual Safe States | Medium | Google | [LC 802](https://leetcode.com/problems/find-eventual-safe-states/) |

---

## 5. Union-Find (Disjoint Set Union)

### Concept

Maintains a forest of disjoint sets with two ops:
- `find(x)` — return the root of `x`'s set.
- `union(x, y)` — merge the two sets.

With **path compression** and **union by rank**, both ops are essentially `O(α(n)) ≈ O(1)`.

```java
class UnionFind {
    private final int[] parent, rank;
    private int components;

    public UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        components = n;
        for (int i = 0; i < n; i++) parent[i] = i;
    }
    public int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);   // path compression
        return parent[x];
    }
    public boolean union(int x, int y) {
        int rx = find(x), ry = find(y);
        if (rx == ry) return false;                         // already connected
        if (rank[rx] < rank[ry])      parent[rx] = ry;
        else if (rank[rx] > rank[ry]) parent[ry] = rx;
        else { parent[ry] = rx; rank[rx]++; }
        components--;
        return true;
    }
    public int getComponents() { return components; }
}
```

### Example: Number of Provinces

```java
// LC 547 - Number of Provinces: Count connected components in an n×n connectivity matrix using Union-Find
// Time: O(n^2 * α(n)) | Space: O(n)
public int findCircleNum(int[][] isConnected) {
    int n = isConnected.length;
    UnionFind uf = new UnionFind(n);
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++)
            if (isConnected[i][j] == 1) uf.union(i, j);
    return uf.getComponents();
}
```

### When to use Union-Find vs DFS

- **Use Union-Find** when edges arrive incrementally (online), or for **MST (Kruskal)**, or for
  *connectivity queries*.
- **Use DFS/BFS** when the graph is given upfront and you just need to traverse.

### Practice — Union Find

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Number of Provinces | Medium | Amazon, MSFT | [LC 547](https://leetcode.com/problems/number-of-provinces/) |
| 2 | Redundant Connection | Medium | Amazon | [LC 684](https://leetcode.com/problems/redundant-connection/) |
| 3 | Accounts Merge | Medium | Amazon, FB | [LC 721](https://leetcode.com/problems/accounts-merge/) |
| 4 | Number of Islands II | Hard | Google, FB | [LC 305](https://leetcode.com/problems/number-of-islands-ii/) |
| 5 | Most Stones Removed with Same Row or Column | Medium | Amazon | [LC 947](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/) |
| 6 | Satisfiability of Equality Equations | Medium | Google | [LC 990](https://leetcode.com/problems/satisfiability-of-equality-equations/) |
| 7 | Smallest String With Swaps | Medium | FB | [LC 1202](https://leetcode.com/problems/smallest-string-with-swaps/) |
| 8 | Graph Valid Tree | Medium | Amazon | [LC 261](https://leetcode.com/problems/graph-valid-tree/) |

---

## 6. Shortest Path

### 6.1 Dijkstra (non-negative weights, single source)

```java
// Dijkstra (Single Source, Non-Negative Weights): Shortest distances from src using a min-heap with lazy stale-entry skip
// Time: O((V + E) log V) | Space: O(V + E)
public int[] dijkstra(int n, List<List<int[]>> adj, int src) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[src] = 0;
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);     // {node, distSoFar}
    pq.offer(new int[]{src, 0});
    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        int u = cur[0], d = cur[1];
        if (d > dist[u]) continue;            // stale entry — skip
        for (int[] e : adj.get(u)) {
            int v = e[0], w = e[1];
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.offer(new int[]{v, dist[v]});
            }
        }
    }
    return dist;
}
```

**Mnemonic**: *"Greedy BFS by distance, with a min-heap."*

Complexity: `O((V + E) log V)` with binary heap.

### 6.2 Bellman-Ford (handles negative weights)

```java
// Bellman-Ford (Handles Negative Weights): Relax every edge V-1 times; one more relax detects a negative cycle
// Time: O(V * E) | Space: O(V)
public int[] bellmanFord(int n, int[][] edges, int src) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[src] = 0;
    for (int i = 0; i < n - 1; i++) {                // V-1 relaxations
        for (int[] e : edges) {
            int u = e[0], v = e[1], w = e[2];
            if (dist[u] != Integer.MAX_VALUE && dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
            }
        }
    }
    // optional: detect negative cycle by trying one more relaxation
    return dist;
}
```

### 6.3 Floyd-Warshall (all pairs, dense)

```java
// Floyd-Warshall (All Pairs Shortest Path): DP over an intermediate vertex k for every (i, j) pair
// Time: O(V^3) | Space: O(V^2)
public int[][] floydWarshall(int n, int[][][] edges) {
    int[][] d = new int[n][n];
    for (int[] row : d) Arrays.fill(row, 1_000_000_000);
    for (int i = 0; i < n; i++) d[i][i] = 0;
    for (int[] e : edges[0]) d[e[0]][e[1]] = Math.min(d[e[0]][e[1]], e[2]);

    for (int k = 0; k < n; k++)
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++)
                if (d[i][k] + d[k][j] < d[i][j])
                    d[i][j] = d[i][k] + d[k][j];
    return d;
}
```

`O(n³)`. Useful for small `n ≤ 400`.

### 6.4 0-1 BFS (Deque) — Dijkstra alternative when edge weights are 0 or 1

```java
// 0-1 BFS: Dijkstra alternative when edge weights are only 0 or 1; use a deque (push front for 0, back for 1)
// Time: O(V + E) | Space: O(V)
public int zeroOneBFS(int n, List<List<int[]>> adj, int src, int dst) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[src] = 0;
    Deque<Integer> dq = new ArrayDeque<>();
    dq.offer(src);
    while (!dq.isEmpty()) {
        int u = dq.pollFirst();
        for (int[] e : adj.get(u)) {
            int v = e[0], w = e[1];
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                if (w == 0) dq.offerFirst(v);
                else        dq.offerLast(v);
            }
        }
    }
    return dist[dst];
}
```

### Practice — Shortest Path

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Network Delay Time | Medium | Amazon, FB | [LC 743](https://leetcode.com/problems/network-delay-time/) |
| 2 | Cheapest Flights Within K Stops | Medium | Amazon, MSFT | [LC 787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) |
| 3 | Path with Maximum Probability | Medium | Amazon | [LC 1514](https://leetcode.com/problems/path-with-maximum-probability/) |
| 4 | Path with Minimum Effort | Medium | FB | [LC 1631](https://leetcode.com/problems/path-with-minimum-effort/) |
| 5 | Swim in Rising Water | Hard | Google | [LC 778](https://leetcode.com/problems/swim-in-rising-water/) |
| 6 | The Maze II | Medium | Amazon | [LC 505](https://leetcode.com/problems/the-maze-ii/) |
| 7 | Find the City With the Smallest Number of Neighbors at a Threshold Distance | Medium | Amazon | [LC 1334](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/) |

---

## 7. Minimum Spanning Tree

### 7.1 Kruskal's (Union-Find)

Sort edges by weight, then add each edge if it connects two different components.

```java
// Kruskal's MST: Sort edges by weight and union endpoints; an edge joins the tree iff it connects two components
// Time: O(E log E) | Space: O(V)
public int kruskalMST(int n, int[][] edges) {
    Arrays.sort(edges, (a, b) -> a[2] - b[2]);
    UnionFind uf = new UnionFind(n);
    int total = 0;
    for (int[] e : edges) {
        if (uf.union(e[0], e[1])) total += e[2];
    }
    return total;
}
```

### 7.2 Prim's (Heap)

Grow the tree from one vertex; at each step add the cheapest edge to a new vertex.

```java
// Prim's MST: Grow the tree from vertex 0 using a min-heap of crossing edges
// Time: O((V + E) log V) | Space: O(V + E)
public int primMST(int n, List<List<int[]>> adj) {
    boolean[] inMST = new boolean[n];
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
    pq.offer(new int[]{0, 0});
    int total = 0, taken = 0;
    while (!pq.isEmpty() && taken < n) {
        int[] cur = pq.poll();
        if (inMST[cur[0]]) continue;
        inMST[cur[0]] = true;
        total += cur[1];
        taken++;
        for (int[] e : adj.get(cur[0]))
            if (!inMST[e[0]]) pq.offer(new int[]{e[0], e[1]});
    }
    return total;
}
```

### Practice — MST

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Min Cost to Connect All Points | Medium | Amazon | [LC 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/) |
| 2 | Connecting Cities With Minimum Cost | Medium | Amazon | [LC 1135](https://leetcode.com/problems/connecting-cities-with-minimum-cost/) |
| 3 | Optimize Water Distribution in a Village | Hard | Amazon, Google | [LC 1168](https://leetcode.com/problems/optimize-water-distribution-in-a-village/) |
| 4 | Critical Connections (Tarjan's bridges) | Hard | Amazon, FB | [LC 1192](https://leetcode.com/problems/critical-connections-in-a-network/) |

---

## 8. Cycle Detection

### Undirected — Union-Find

```java
// Cycle Detection (Undirected, Union-Find): Union endpoints of each edge — if both are already connected, there is a cycle
// Time: O(E * α(V)) | Space: O(V)
public boolean hasCycle(int n, int[][] edges) {
    UnionFind uf = new UnionFind(n);
    for (int[] e : edges) {
        if (!uf.union(e[0], e[1])) return true;     // both already in same component
    }
    return false;
}
```

### Directed — DFS with 3 colors (white/gray/black)

```java
// Cycle Detection (Directed, 3-Color DFS): A back edge to a gray (on-stack) vertex means there is a cycle
// Time: O(V + E) | Space: O(V + E)
private List<List<Integer>> adj;
private int[] color;

public boolean hasCycleDirected(int n, int[][] edges) {
    adj = new ArrayList<>();
    color = new int[n];                         // 0=white, 1=gray, 2=black
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) adj.get(e[0]).add(e[1]);
    for (int i = 0; i < n; i++) if (color[i] == 0 && dfsCycle(i)) return true;
    return false;
}
private boolean dfsCycle(int u) {
    color[u] = 1;                                // gray = on current path
    for (int v : adj.get(u)) {
        if (color[v] == 1) return true;          // back edge → cycle
        if (color[v] == 0 && dfsCycle(v)) return true;
    }
    color[u] = 2;                                // done
    return false;
}
```

**Mnemonic**: *"Gray = on current path. If you hit a gray vertex, you've found a cycle."*

### Practice — Cycle Detection

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Course Schedule | Medium | Amazon | [LC 207](https://leetcode.com/problems/course-schedule/) |
| 2 | Redundant Connection | Medium | Amazon | [LC 684](https://leetcode.com/problems/redundant-connection/) |
| 3 | Redundant Connection II (directed) | Hard | Google | [LC 685](https://leetcode.com/problems/redundant-connection-ii/) |
| 4 | Find Eventual Safe States | Medium | Google | [LC 802](https://leetcode.com/problems/find-eventual-safe-states/) |
| 5 | Critical Connections | Hard | Amazon | [LC 1192](https://leetcode.com/problems/critical-connections-in-a-network/) |

---

## 9. Connected Components / Bipartite

### Connected Components — DFS or Union-Find (covered above)

### Bipartite Check (2-coloring with BFS)

```java
// LC 785 - Is Graph Bipartite?: Return true if the graph can be 2-colored so no edge connects same-color vertices
// Time: O(V + E) | Space: O(V)
public boolean isBipartite(int[][] graph) {
    int n = graph.length;
    int[] color = new int[n];                    // 0=uncolored, 1, -1
    for (int i = 0; i < n; i++) {
        if (color[i] != 0) continue;
        Queue<Integer> q = new ArrayDeque<>();
        q.offer(i);
        color[i] = 1;
        while (!q.isEmpty()) {
            int u = q.poll();
            for (int v : graph[u]) {
                if (color[v] == 0) { color[v] = -color[u]; q.offer(v); }
                else if (color[v] == color[u]) return false;
            }
        }
    }
    return true;
}
```

### Practice — Components / Bipartite

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Number of Connected Components | Medium | Amazon, FB | [LC 323](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) |
| 2 | Is Graph Bipartite? | Medium | FB | [LC 785](https://leetcode.com/problems/is-graph-bipartite/) |
| 3 | Possible Bipartition | Medium | FB | [LC 886](https://leetcode.com/problems/possible-bipartition/) |
| 4 | Number of Operations to Make Network Connected | Medium | Amazon | [LC 1319](https://leetcode.com/problems/number-of-operations-to-make-network-connected/) |

---

## Topic Summary

```
"Explore everything"                  → DFS or BFS
"Shortest # of edges (unweighted)"    → BFS
"Shortest distance (weights ≥ 0)"     → Dijkstra
"Negative weights"                    → Bellman-Ford
"All pairs shortest path"             → Floyd-Warshall
"Connected components / online union" → Union-Find
"Build order / dependency"            → Topological Sort (Kahn or DFS post-order)
"Min cost to connect all"             → MST (Kruskal/Prim)
"2-color"                             → Bipartite BFS
"Detect cycle in directed graph"      → 3-color DFS or Topo Sort failure
```

**Top time-management tip:** When you see a graph problem, decide in 30 seconds:
1. Weighted? → Dijkstra/Bellman-Ford. Else → BFS.
2. Need ordering? → Topological Sort.
3. Need connectivity / merging? → Union-Find.
4. Need to enumerate paths? → DFS + backtracking.

---

> Next: [`11-trie.md`](./11-trie.md) — fast prefix queries.


---

# 11 — Trie (Prefix Tree)

> A Trie is a tree where every node represents a single character. Use it whenever the problem involves
> **prefix queries**, **autocomplete**, **dictionary lookup**, or **XOR over numbers**.

## Patterns Covered

1. [Standard Trie (Insert / Search / StartsWith)](#1-standard-trie)
2. [Autocomplete / Prefix Suggestions](#2-autocomplete)
3. [Word Search / Multi-Pattern Match (Trie + DFS)](#3-word-search--multi-pattern-match)
4. [Bitwise Trie (XOR Problems)](#4-bitwise-trie-xor-problems)

---

## TrieNode Definition

```java
class TrieNode {
    TrieNode[] children = new TrieNode[26];     // for lowercase a-z; use HashMap for general
    boolean isWord;
}
```

**For general charset / Unicode**, use:
```java
class TrieNode {
    Map<Character, TrieNode> children = new HashMap<>();
    boolean isWord;
}
```

---

## 1. Standard Trie

### Insert / Search / StartsWith

```java
// LC 208 - Implement Trie (Prefix Tree): Support insert, search, and startsWith over lowercase a-z words
// Time: insert/search/startsWith O(L) where L = word length | Space: O(total chars * 26)
class Trie {
    private final TrieNode root = new TrieNode();

    public void insert(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int i = c - 'a';
            if (node.children[i] == null) node.children[i] = new TrieNode();
            node = node.children[i];
        }
        node.isWord = true;
    }
    public boolean search(String word) {
        TrieNode node = walk(word);
        return node != null && node.isWord;
    }
    public boolean startsWith(String prefix) {
        return walk(prefix) != null;
    }
    private TrieNode walk(String s) {
        TrieNode node = root;
        for (char c : s.toCharArray()) {
            node = node.children[c - 'a'];
            if (node == null) return null;
        }
        return node;
    }
}
```

**Time complexity** (per word/prefix of length L):
- Insert: `O(L)`
- Search: `O(L)`
- Memory: `O(total chars across words × 26)`

**Trick**: Use `boolean isWord` to distinguish complete words from mere prefixes.

### Practice — Standard Trie

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Implement Trie (Prefix Tree) | Medium | Amazon, MSFT, Google | [LC 208](https://leetcode.com/problems/implement-trie-prefix-tree/) |
| 2 | Implement Trie II | Medium | Amazon | [LC 1804](https://leetcode.com/problems/implement-trie-ii-prefix-tree/) |
| 3 | Add and Search Word - Data Structure Design | Medium | FB, Amazon | [LC 211](https://leetcode.com/problems/design-add-and-search-words-data-structure/) |
| 4 | Replace Words | Medium | Amazon | [LC 648](https://leetcode.com/problems/replace-words/) |
| 5 | Longest Common Prefix | Easy | Amazon, MSFT | [LC 14](https://leetcode.com/problems/longest-common-prefix/) |
| 6 | Map Sum Pairs | Medium | Akuna | [LC 677](https://leetcode.com/problems/map-sum-pairs/) |

---

## 2. Autocomplete

### Concept

After inserting words into a Trie, walk down to the prefix node and DFS to collect all words.

```java
// LC 1268 - Search Suggestions System: For each prefix of searchWord, return up to 3 lexicographically smallest matching products
// Time: O(N * L + |searchWord| * (L + K)) where K = 3 | Space: O(N * L)
public List<List<String>> suggestedProducts(String[] products, String searchWord) {
    Trie trie = new Trie();
    for (String p : products) trie.insert(p);

    List<List<String>> res = new ArrayList<>();
    StringBuilder pref = new StringBuilder();
    for (char c : searchWord.toCharArray()) {
        pref.append(c);
        res.add(trie.suggest(pref.toString(), 3));
    }
    return res;
}
```

```java
// Trie Suggest Helpers: Walk to the prefix node, then DFS in lexicographic (a-z) order collecting up to `limit` words
// Time: O(L + K * L) per query (K = limit) | Space: O(L)
public List<String> suggest(String prefix, int limit) {
    List<String> out = new ArrayList<>();
    TrieNode node = walk(prefix);
    if (node == null) return out;
    dfsCollect(node, new StringBuilder(prefix), out, limit);
    return out;
}
private void dfsCollect(TrieNode node, StringBuilder cur, List<String> out, int limit) {
    if (out.size() == limit) return;
    if (node.isWord) out.add(cur.toString());
    for (int i = 0; i < 26; i++) {
        if (node.children[i] != null) {
            cur.append((char)('a' + i));
            dfsCollect(node.children[i], cur, out, limit);
            cur.deleteCharAt(cur.length() - 1);
        }
    }
}
```

**Mnemonic**: *"Trie walk → DFS lexicographic → cap at K"*. Children iterated `0..25` automatically gives sorted order.

### Practice — Autocomplete

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Search Suggestions System | Medium | Amazon | [LC 1268](https://leetcode.com/problems/search-suggestions-system/) |
| 2 | Design Search Autocomplete System | Hard | Google | [LC 642](https://leetcode.com/problems/design-search-autocomplete-system/) |
| 3 | Top K Frequent Words | Medium | Amazon, Bloomberg | [LC 692](https://leetcode.com/problems/top-k-frequent-words/) |

---

## 3. Word Search / Multi-Pattern Match

### Concept

Combine **Trie + DFS** to search for many patterns in a board (or text) at once.

```java
// LC 212 - Word Search II: Given a board and a list of words, return all words formable by adjacent (4-dir) cell sequences without reusing cells
// Time: O(M * N * 4^L) where L = max word length | Space: O(total chars in dict)
class Solution {
    static class Node {
        Node[] children = new Node[26];
        String word;        // store complete word at end node — convenient for collection
    }
    private static final int[][] DIRS = {{-1,0},{1,0},{0,-1},{0,1}};

    public List<String> findWords(char[][] board, String[] words) {
        Node root = build(words);
        List<String> res = new ArrayList<>();
        for (int i = 0; i < board.length; i++)
            for (int j = 0; j < board[0].length; j++)
                dfs(board, i, j, root, res);
        return res;
    }
    private Node build(String[] words) {
        Node root = new Node();
        for (String w : words) {
            Node node = root;
            for (char c : w.toCharArray()) {
                int i = c - 'a';
                if (node.children[i] == null) node.children[i] = new Node();
                node = node.children[i];
            }
            node.word = w;
        }
        return root;
    }
    private void dfs(char[][] b, int r, int c, Node node, List<String> res) {
        if (r < 0 || r >= b.length || c < 0 || c >= b[0].length) return;
        char ch = b[r][c];
        if (ch == '#' || node.children[ch - 'a'] == null) return;
        node = node.children[ch - 'a'];
        if (node.word != null) {
            res.add(node.word);
            node.word = null;        // de-dup
        }
        b[r][c] = '#';
        for (int[] d : DIRS) dfs(b, r + d[0], c + d[1], node, res);
        b[r][c] = ch;
    }
}
```

**Why this is fast**: Without a Trie, you'd run a separate DFS for each word (`O(n_words × cells × 4^L)`).
With the Trie you walk **all words simultaneously** in a single grid DFS (`O(cells × 4^L)`).

### Practice — Trie + DFS

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Word Search II | Hard | Amazon, MSFT, Google | [LC 212](https://leetcode.com/problems/word-search-ii/) |
| 2 | Concatenated Words | Hard | Amazon | [LC 472](https://leetcode.com/problems/concatenated-words/) |
| 3 | Stream of Characters | Hard | Google | [LC 1032](https://leetcode.com/problems/stream-of-characters/) |
| 4 | Palindrome Pairs | Hard | Airbnb | [LC 336](https://leetcode.com/problems/palindrome-pairs/) |

---

## 4. Bitwise Trie (XOR Problems)

### Concept

Insert each number's 32-bit binary representation into a Trie (each node has 0/1 children). Then to
**maximize XOR** of a query against the dataset, at each bit greedily go to the *opposite* child
(bit flipped) if it exists.

```java
// LC 421 - Maximum XOR of Two Numbers in an Array: Return the maximum value of a[i] XOR a[j] over all pairs
// Time: O(n * 32) | Space: O(n * 32)
class XorTrie {
    static class Node {
        Node[] kids = new Node[2];
    }
    private final Node root = new Node();
    public void insert(int x) {
        Node cur = root;
        for (int i = 31; i >= 0; i--) {
            int b = (x >> i) & 1;
            if (cur.kids[b] == null) cur.kids[b] = new Node();
            cur = cur.kids[b];
        }
    }
    public int maxXor(int x) {
        Node cur = root;
        int res = 0;
        for (int i = 31; i >= 0; i--) {
            int b = (x >> i) & 1;
            int opp = 1 - b;
            if (cur.kids[opp] != null) { res |= (1 << i); cur = cur.kids[opp]; }
            else                        { cur = cur.kids[b]; }
        }
        return res;
    }
}

public int findMaximumXOR(int[] nums) {
    XorTrie t = new XorTrie();
    int best = 0;
    for (int n : nums) t.insert(n);
    for (int n : nums) best = Math.max(best, t.maxXor(n));
    return best;
}
```

**Mnemonic**: *"For max XOR, every bit prefers the opposite. The Trie helps you check 'does someone
have the opposite bit at this level?' in O(1)."*

### Practice — Bitwise Trie

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Maximum XOR of Two Numbers in an Array | Medium | Google | [LC 421](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) |
| 2 | Maximum XOR With an Element From Array | Hard | Google | [LC 1707](https://leetcode.com/problems/maximum-xor-with-an-element-from-array/) |
| 3 | Count Pairs With XOR in a Range | Hard | Codeforces-style | [LC 1803](https://leetcode.com/problems/count-pairs-with-xor-in-a-range/) |

---

## Topic Summary

```
"Insert / search / startsWith strings"  → Standard Trie
"Suggest top K with given prefix"       → Trie + DFS, sorted by char
"Find many patterns in board / text"    → Trie + DFS over the input
"Maximize XOR of a number against set"  → Bit Trie (greedy opposite-bit walk)
```

**Memory tip**: A Trie can be expensive (`26 × #nodes`). For huge dictionaries, use a `HashMap<Character, Node>`
inside each node — sparse but more memory-efficient.

---

> Next: [`12-dynamic-programming.md`](./12-dynamic-programming.md) — the most feared and most loved.


---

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


---

# 13 — Greedy

> A greedy algorithm makes the **locally optimal choice** at each step, hoping it leads to a global optimum.
> The trick is **proving** (or recognizing) that local optimum = global optimum for the given problem.

## Patterns Covered

1. [Greedy Foundations — Sort & Sweep](#1-greedy-foundations)
2. [Activity Selection / Interval Scheduling](#2-activity-selection)
3. [Interval Merging / Removing](#3-interval-problems)
4. [Jump Game Family](#4-jump-game-family)
5. [Stock / Profit (Greedy view)](#5-stock--profit)
6. [Huffman Coding](#6-huffman-coding)
7. [Other Classic Greedy Problems](#7-other-classic-greedy-problems)

---

## 1. Greedy Foundations

### When does greedy work?

A greedy algorithm works when the problem has the **greedy choice property** AND **optimal substructure**.

In practice, you rarely prove this in an interview. Instead, you:
1. **Spot a pattern** ("interval", "schedule", "minimum coins", "always pick smallest/largest").
2. **Sort or use a heap** to access the next-best option in `O(log n)`.
3. **Verify with examples** — try a tricky test case in your head.

If greedy *seems* to fail on some example → fall back to DP.

### The 3-step Greedy Recipe
1. **Sort by something** (start time, end time, ratio, deadline...).
2. **Sweep through** picking the next-best option.
3. **Prove (or sanity-check) by exchange argument**: "If a different choice were better, I could swap mine with it without losing anything."

---

## 2. Activity Selection

### Concept

Given activities with start/end times, pick the **maximum number** of non-overlapping activities.
**Sort by END time**, then greedily take the first available.

```java
// Activity Selection: Max number of non-overlapping intervals (sort by end time, pick greedily)
// Time: O(n log n) | Space: O(1)
public int activitySelection(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[1] - b[1]);     // sort by END
    int count = 0, lastEnd = Integer.MIN_VALUE;
    for (int[] iv : intervals) {
        if (iv[0] >= lastEnd) {
            count++;
            lastEnd = iv[1];
        }
    }
    return count;
}
```

**Mnemonic**: *"Earliest finish wins."* By picking the activity that ends first, we maximize the
remaining time for the rest.

### Example: Non-overlapping Intervals

```java
// LC 435 - Non-overlapping Intervals: Min intervals to remove so the remaining ones don't overlap
// Time: O(n log n) | Space: O(1)
public int eraseOverlapIntervals(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[1] - b[1]);
    int kept = 0, lastEnd = Integer.MIN_VALUE;
    for (int[] iv : intervals) {
        if (iv[0] >= lastEnd) { kept++; lastEnd = iv[1]; }
    }
    return intervals.length - kept;
}
```

### Practice — Activity Selection

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Non-overlapping Intervals | Medium | FB, Salesforce | [LC 435](https://leetcode.com/problems/non-overlapping-intervals/) |
| 2 | Minimum Number of Arrows to Burst Balloons | Medium | Salesforce | [LC 452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) |
| 3 | Maximum Length of Pair Chain | Medium | Google | [LC 646](https://leetcode.com/problems/maximum-length-of-pair-chain/) |
| 4 | Two City Scheduling | Medium | Amazon | [LC 1029](https://leetcode.com/problems/two-city-scheduling/) |

---

## 3. Interval Problems

### Merge Intervals (recap from Arrays)

```java
// LC 56 - Merge Intervals: Merge all overlapping intervals and return the non-overlapping result
// Time: O(n log n) | Space: O(n)
public int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
    List<int[]> merged = new ArrayList<>();
    for (int[] cur : intervals) {
        if (!merged.isEmpty() && cur[0] <= merged.get(merged.size() - 1)[1]) {
            merged.get(merged.size() - 1)[1] = Math.max(merged.get(merged.size() - 1)[1], cur[1]);
        } else {
            merged.add(cur);
        }
    }
    return merged.toArray(new int[0][]);
}
```

### Meeting Rooms II (Heap)

```java
// LC 253 - Meeting Rooms II: Minimum number of conference rooms needed to hold all meetings
// Time: O(n log n) | Space: O(n)
public int minMeetingRooms(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
    PriorityQueue<Integer> ends = new PriorityQueue<>();
    for (int[] iv : intervals) {
        if (!ends.isEmpty() && ends.peek() <= iv[0]) ends.poll();
        ends.offer(iv[1]);
    }
    return ends.size();
}
```

### Interval Tip
- **Maximize count** of non-overlapping → sort by **end**.
- **Merge overlapping** → sort by **start**.
- **Number of resources at peak** → either heap-of-end-times OR sweep-line `+1/-1`.

---

## 4. Jump Game Family

### Jump Game I (can you reach the end?) — Greedy

```java
// LC 55 - Jump Game: Determine if you can reach the last index from index 0
// Time: O(n) | Space: O(1)
public boolean canJump(int[] nums) {
    int reach = 0;
    for (int i = 0; i < nums.length; i++) {
        if (i > reach) return false;
        reach = Math.max(reach, i + nums[i]);
    }
    return true;
}
```

### Jump Game II (min jumps to reach end)

```java
// LC 45 - Jump Game II: Minimum number of jumps to reach the last index (BFS-like greedy)
// Time: O(n) | Space: O(1)
public int jump(int[] nums) {
    int jumps = 0, end = 0, farthest = 0;
    for (int i = 0; i < nums.length - 1; i++) {
        farthest = Math.max(farthest, i + nums[i]);
        if (i == end) {
            jumps++;
            end = farthest;
        }
    }
    return jumps;
}
```

**Mnemonic**: *"Track the **farthest** I can reach. When I exhaust my current 'jump's range, take a new jump."*

### Practice — Jump Game

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Jump Game | Medium | Amazon | [LC 55](https://leetcode.com/problems/jump-game/) |
| 2 | Jump Game II | Medium | Amazon, FB | [LC 45](https://leetcode.com/problems/jump-game-ii/) |
| 3 | Jump Game III | Medium | Google | [LC 1306](https://leetcode.com/problems/jump-game-iii/) |
| 4 | Video Stitching | Medium | Google | [LC 1024](https://leetcode.com/problems/video-stitching/) |
| 5 | Minimum Number of Taps to Open to Water a Garden | Hard | Amazon | [LC 1326](https://leetcode.com/problems/minimum-number-of-taps-to-open-to-water-a-garden/) |

---

## 5. Stock / Profit

### Best Time to Buy and Sell II — Greedy

```java
// LC 122 - Best Time to Buy and Sell Stock II: Max profit with unlimited transactions (capture every uphill)
// Time: O(n) | Space: O(1)
public int maxProfit(int[] prices) {
    int profit = 0;
    for (int i = 1; i < prices.length; i++)
        if (prices[i] > prices[i - 1]) profit += prices[i] - prices[i - 1];
    return profit;
}
```

**Greedy intuition**: Capture every uphill segment. Equivalent to: buy at every local min, sell at every local max.

### Gas Station

```java
// LC 134 - Gas Station: Find starting station index to complete a circular tour, else -1
// Time: O(n) | Space: O(1)
public int canCompleteCircuit(int[] gas, int[] cost) {
    int total = 0, tank = 0, start = 0;
    for (int i = 0; i < gas.length; i++) {
        int diff = gas[i] - cost[i];
        total += diff;
        tank += diff;
        if (tank < 0) { start = i + 1; tank = 0; }       // give up, restart
    }
    return total >= 0 ? start : -1;
}
```

**Mnemonic**: *"If total ≥ 0 a solution exists. The first index after a 'fail' must be the start."*

---

## 6. Huffman Coding

### Concept

Build an optimal **prefix code** (no codeword is a prefix of another) using a min-heap.

```java
// Huffman Coding: Build an optimal prefix-code tree by greedily merging the two lowest-frequency nodes
// Time: O(n log n) | Space: O(n)
class HuffmanNode {
    int freq;
    char ch;
    HuffmanNode left, right;
    HuffmanNode(char ch, int freq) { this.ch = ch; this.freq = freq; }
}

public HuffmanNode buildHuffman(Map<Character, Integer> frequencies) {
    PriorityQueue<HuffmanNode> pq = new PriorityQueue<>((a, b) -> a.freq - b.freq);
    for (var e : frequencies.entrySet()) pq.offer(new HuffmanNode(e.getKey(), e.getValue()));
    while (pq.size() > 1) {
        HuffmanNode a = pq.poll(), b = pq.poll();
        HuffmanNode parent = new HuffmanNode('\0', a.freq + b.freq);
        parent.left = a; parent.right = b;
        pq.offer(parent);
    }
    return pq.poll();      // root
}
```

**Mnemonic**: *"Greedily merge the two smallest. The most frequent characters end up nearest to the root → shortest codes."*

### Related

- **Minimum Cost to Connect Sticks (LC 1167)** is literally Huffman with numbers.
- **Trapping Water cost** problems often reduce to similar merging logic.

### Practice — Huffman / Greedy Merge

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Minimum Cost to Connect Sticks | Medium | Amazon | [LC 1167](https://leetcode.com/problems/minimum-cost-to-connect-sticks/) |
| 2 | Last Stone Weight | Easy | Amazon | [LC 1046](https://leetcode.com/problems/last-stone-weight/) |
| 3 | Reorganize String | Medium | Amazon, Google, FB | [LC 767](https://leetcode.com/problems/reorganize-string/) |

---

## 7. Other Classic Greedy Problems

### 7.1 Lemonade Change (LC 860)

Always pay change with the **biggest available bills first**.

### 7.2 Assign Cookies (LC 455)

Sort both arrays, then two-pointer — give smallest cookie that satisfies the smallest greedy child.

### 7.3 Boats to Save People (LC 881)

Sort weights, then two pointers — pair the heaviest with the lightest if possible.

```java
// LC 881 - Boats to Save People: Min boats so each carries <= 2 people with total weight <= limit
// Time: O(n log n) | Space: O(1)
public int numRescueBoats(int[] people, int limit) {
    Arrays.sort(people);
    int l = 0, r = people.length - 1, boats = 0;
    while (l <= r) {
        if (people[l] + people[r] <= limit) l++;
        r--; boats++;
    }
    return boats;
}
```

### 7.4 Candy (LC 135)

Two passes: left-to-right (each child > left neighbor gets +1), then right-to-left.

```java
// LC 135 - Candy: Min candies such that each child gets >= 1 and higher-rated neighbors get more
// Time: O(n) | Space: O(n)
public int candy(int[] ratings) {
    int n = ratings.length;
    int[] candy = new int[n];
    Arrays.fill(candy, 1);
    for (int i = 1; i < n; i++) if (ratings[i] > ratings[i-1]) candy[i] = candy[i-1] + 1;
    for (int i = n - 2; i >= 0; i--) if (ratings[i] > ratings[i+1]) candy[i] = Math.max(candy[i], candy[i+1] + 1);
    int sum = 0;
    for (int c : candy) sum += c;
    return sum;
}
```

### 7.5 Task Scheduler (covered in Heap chapter)

### 7.6 Partition Labels (LC 763)

```java
// LC 763 - Partition Labels: Partition string into max parts so each letter appears in at most one part
// Time: O(n) | Space: O(1)
public List<Integer> partitionLabels(String s) {
    int[] last = new int[26];
    for (int i = 0; i < s.length(); i++) last[s.charAt(i) - 'a'] = i;
    List<Integer> res = new ArrayList<>();
    int start = 0, end = 0;
    for (int i = 0; i < s.length(); i++) {
        end = Math.max(end, last[s.charAt(i) - 'a']);
        if (i == end) { res.add(end - start + 1); start = i + 1; }
    }
    return res;
}
```

**Trick**: Track each character's **last** index. Extend the partition's `end` until you reach it.

### Practice — Other Greedy Classics

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Lemonade Change | Easy | Amazon | [LC 860](https://leetcode.com/problems/lemonade-change/) |
| 2 | Assign Cookies | Easy | Apple | [LC 455](https://leetcode.com/problems/assign-cookies/) |
| 3 | Boats to Save People | Medium | Amazon | [LC 881](https://leetcode.com/problems/boats-to-save-people/) |
| 4 | Candy | Hard | Amazon, FB | [LC 135](https://leetcode.com/problems/candy/) |
| 5 | Partition Labels | Medium | Amazon, FB, Salesforce | [LC 763](https://leetcode.com/problems/partition-labels/) |
| 6 | Gas Station | Medium | Amazon | [LC 134](https://leetcode.com/problems/gas-station/) |
| 7 | Queue Reconstruction by Height | Medium | Amazon, Google | [LC 406](https://leetcode.com/problems/queue-reconstruction-by-height/) |
| 8 | Minimum Number of Refueling Stops | Hard | Amazon | [LC 871](https://leetcode.com/problems/minimum-number-of-refueling-stops/) |
| 9 | Hand of Straights | Medium | Google | [LC 846](https://leetcode.com/problems/hand-of-straights/) |
| 10 | Wiggle Subsequence | Medium | Google | [LC 376](https://leetcode.com/problems/wiggle-subsequence/) |

---

## Topic Summary

```
"Sort by end → pick greedy"            → Activity Selection
"Sort by start → merge"                → Interval Merging
"Always take the cheapest / smallest"  → Heap-based greedy (Huffman, Connect Sticks)
"Capture every uphill"                 → Stock II
"Track farthest reachable"             → Jump Game
"Track last seen index"                → Partition Labels
"Two pointers from ends after sort"    → Pair-up problems (Boats, Assign Cookies)
```

**How to know it's greedy and not DP?**
- **Greedy** if you can prove (or strongly intuit) that one choice never hurts the future.
- **DP** if you need to consider multiple choices and their downstream effects.
- When in doubt, write a brute force, look at small examples, and see if a greedy heuristic always agrees.

**Common mistake**: Sorting by the wrong attribute. *Activity selection by start time fails!* Always reason about why you sort the way you do.

---

> Next: [`14-bit-manipulation.md`](./14-bit-manipulation.md) — XOR magic and bit tricks.


---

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


---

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


---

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
