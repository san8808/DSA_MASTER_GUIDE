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
