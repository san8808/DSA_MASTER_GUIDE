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
