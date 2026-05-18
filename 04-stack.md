# Topic 4: Stack

## Theory

A **Stack** is a LIFO (Last-In-First-Out) data structure. In Java:

```java
Deque<Integer> stack = new ArrayDeque<>();   // preferred (faster than java.util.Stack)
stack.push(1);
stack.push(2);
stack.peek();   // 2
stack.pop();    // 2
stack.isEmpty();
```

> Don't use `java.util.Stack` in interviews — it's synchronized and slower. Use `Deque<E> = new ArrayDeque<>()`.

### When Stacks Win
1. **Matching pairs** — parentheses, tags, brackets.
2. **Monotonic stack** — for "next greater / smaller element" problems in O(n).
3. **Expression evaluation** — postfix/infix.
4. **DFS iterative** — replace recursion.
5. **Function-call backtracking** — undo operations.

### Monotonic Stack
A stack where elements are kept in increasing (or decreasing) order. Used to answer:
> "For each element, what is the next greater (or previous smaller) element?"

Each element is pushed and popped at most once → **O(n)**.

---

## 16. Valid Parentheses

> Given a string of `()[]{}`, return `true` if every open bracket is closed by the **same type**, in correct order.

**Example**: `"()[]{}"` → true; `"(]"` → false

### Brute Force — O(n²) (and inelegant)
Repeatedly remove `()`, `[]`, `{}` substrings until stable; valid iff string becomes empty.

### Optimal — O(n) time, O(n) space
**Insight**: push every opener; on a closer, the top of the stack must match.

```java
public boolean isValid(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    Map<Character, Character> match = Map.of(')', '(', ']', '[', '}', '{');

    for (char c : s.toCharArray()) {
        if (match.containsValue(c)) {
            stack.push(c);
        } else {
            if (stack.isEmpty() || stack.pop() != match.get(c)) return false;
        }
    }
    return stack.isEmpty();
}
```

**Edge cases**: empty string (true), only closers (false), unclosed openers (false).

---

## 17. Largest Rectangle in Histogram

> Each `heights[i]` is the height of bar `i` (width = 1). Find the area of the **largest rectangle** that fits inside the histogram.

**Example**: `[2,1,5,6,2,3]` → `10` (bars at index 2 and 3, height 5, width 2 — wait: actually bars 2,3 give 5×2=10; the answer 10 comes from height 5 with width 2.)

### Brute Force — O(n²)
For each bar `i`, expand left and right while bars are ≥ `heights[i]`; area = `heights[i] * width`.

```java
public int largestRectangleArea(int[] h) {
    int n = h.length, best = 0;
    for (int i = 0; i < n; i++) {
        int left = i, right = i;
        while (left > 0 && h[left - 1] >= h[i]) left--;
        while (right < n - 1 && h[right + 1] >= h[i]) right++;
        best = Math.max(best, h[i] * (right - left + 1));
    }
    return best;
}
```

### Optimal — O(n) time, O(n) space (Monotonic Stack)
**Insight**: for each bar `i`, we need:
- The **nearest smaller bar to the left** → defines left boundary
- The **nearest smaller bar to the right** → defines right boundary

Use a stack that keeps bars in **increasing** height. When we see a bar shorter than the top, pop and compute the rectangle whose height = popped bar.

```java
public int largestRectangleArea(int[] heights) {
    Deque<Integer> stack = new ArrayDeque<>();   // indices, heights increasing
    int best = 0, n = heights.length;

    for (int i = 0; i <= n; i++) {
        int curr = (i == n) ? 0 : heights[i];     // sentinel forces final flush
        while (!stack.isEmpty() && heights[stack.peek()] > curr) {
            int top = stack.pop();
            int height = heights[top];
            int width = stack.isEmpty() ? i : i - stack.peek() - 1;
            best = Math.max(best, height * width);
        }
        stack.push(i);
    }
    return best;
}
```

**Why this works**: when we pop bar `top`, every bar between `stack.peek() + 1` and `i - 1` is **at least as tall** as `heights[top]` (otherwise they'd already have been popped). So `heights[top]` extends across that whole range.

---

## Topic Summary

| Problem | Trick |
|---------|-------|
| Valid Parentheses | Stack of openers; on closer, top must match |
| Largest Rectangle in Histogram | Monotonic increasing stack; on smaller bar, pop and compute |
