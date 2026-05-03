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
