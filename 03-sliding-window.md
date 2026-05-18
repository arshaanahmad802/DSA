# Topic 3: Sliding Window

## Theory

A **sliding window** is a contiguous range `[left, right]` over an array/string that **expands** by moving `right` forward and **shrinks** by moving `left` forward, never going backward. Each pointer moves at most n times → **O(n)** total.

### Two Flavors

1. **Fixed-size window** — window of length k. Slide one step at a time.
2. **Variable-size window** — grow `right` greedily; shrink `left` only while a constraint is **violated**.

### Template (variable size)

```java
int left = 0, best = 0;
Map<Character, Integer> count = new HashMap<>();
for (int right = 0; right < s.length(); right++) {
    char c = s.charAt(right);
    count.merge(c, 1, Integer::sum);              // expand

    while (/* window is invalid */) {
        char lc = s.charAt(left);
        count.merge(lc, -1, Integer::sum);
        if (count.get(lc) == 0) count.remove(lc);
        left++;                                   // shrink
    }
    best = Math.max(best, right - left + 1);
}
```

### When to Use
- Find the **longest / shortest / count of** contiguous subarray/substring satisfying a condition.
- The condition is **monotonic** (adding more elements can only make it harder; removing makes it easier).

---

## 13. Longest Substring Without Repeating Characters

> Find the length of the longest substring with all distinct characters.

**Example**: `"abcabcbb"` → `3` (`"abc"`)

### Brute Force — O(n³) or O(n²)
Try every substring, check if it has duplicates using a `Set`.

### Optimal — O(n) time, O(min(n, charset)) space
**Insight**: keep a window of distinct chars. When `s[right]` is already in the window, **shrink from left** until the duplicate is removed.

```java
public int lengthOfLongestSubstring(String s) {
    Set<Character> window = new HashSet<>();
    int left = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        while (window.contains(s.charAt(right))) {
            window.remove(s.charAt(left++));
        }
        window.add(s.charAt(right));
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**Faster variant**: store the **last index** of each char in a map; jump `left` directly past it.

```java
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> last = new HashMap<>();
    int left = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (last.containsKey(c) && last.get(c) >= left) {
            left = last.get(c) + 1;
        }
        last.put(c, right);
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

---

## 14. Longest Repeating Character Replacement

> Given a string `s` and integer `k`, you can replace **any `k` characters** with any letter. Return the length of the longest substring containing the same letter after replacement.

**Example**: `s = "AABABBA"`, `k = 1` → `4` (`"AABA"` → `"AAAA"`)

### Brute Force — O(n²)
Try every substring; check if `len - maxFreqInside ≤ k`.

### Optimal — O(n) time, O(26) space
**Insight**: a window is valid iff `windowLength - maxFreqInWindow ≤ k`. We track `maxFreq`. When invalid, shrink from left.

A subtle but powerful trick: we **don't need to update `maxFreq` when shrinking** — the answer only grows when we find a new larger `maxFreq`. So we can keep `maxFreq` as a "high-water mark."

```java
public int characterReplacement(String s, int k) {
    int[] count = new int[26];
    int left = 0, maxFreq = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        count[s.charAt(right) - 'A']++;
        maxFreq = Math.max(maxFreq, count[s.charAt(right) - 'A']);

        while (right - left + 1 - maxFreq > k) {
            count[s.charAt(left) - 'A']--;
            left++;
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

---

## 15. Minimum Window Substring

> Given strings `s` and `t`, return the **shortest substring** of `s` that contains every character of `t` (with multiplicity). If none exists, return `""`.

**Example**: `s = "ADOBECODEBANC"`, `t = "ABC"` → `"BANC"`

### Brute Force — O(n²) or worse
Try every substring of `s`, check if it covers `t`.

### Optimal — O(n + m) time, O(charset) space
**Insight**: expand `right` until window contains all chars of `t`; then shrink `left` while still valid; record the shortest. Use a counter `have` (distinct chars satisfied) vs `need` (distinct chars in `t`).

```java
public String minWindow(String s, String t) {
    if (t.isEmpty()) return "";
    Map<Character, Integer> need = new HashMap<>();
    for (char c : t.toCharArray()) need.merge(c, 1, Integer::sum);

    Map<Character, Integer> window = new HashMap<>();
    int have = 0, required = need.size();
    int bestLen = Integer.MAX_VALUE, bestStart = 0;
    int left = 0;

    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        window.merge(c, 1, Integer::sum);
        if (need.containsKey(c) && window.get(c).intValue() == need.get(c).intValue()) {
            have++;
        }

        while (have == required) {
            if (right - left + 1 < bestLen) {
                bestLen = right - left + 1;
                bestStart = left;
            }
            char lc = s.charAt(left);
            window.merge(lc, -1, Integer::sum);
            if (need.containsKey(lc) && window.get(lc) < need.get(lc)) have--;
            left++;
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestStart, bestStart + bestLen);
}
```

**Watch-out**: use `.intValue()` when comparing `Integer` boxed values, or `equals()`. `==` compares references for boxed integers > 127.

---

## Topic Summary

| Problem | Window Validity Rule |
|---------|----------------------|
| Longest Substring No Repeats | All chars distinct |
| Longest Repeating Replacement | `windowLen - maxFreq ≤ k` |
| Minimum Window Substring | `have == required` (every char of t covered) |
