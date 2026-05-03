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
