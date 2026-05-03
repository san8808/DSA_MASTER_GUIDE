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
