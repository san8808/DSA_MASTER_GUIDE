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
