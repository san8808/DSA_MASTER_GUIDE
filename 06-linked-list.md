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
