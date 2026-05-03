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
