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
