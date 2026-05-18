# Topic 2: Two Pointers

## Theory

The **Two Pointers** technique uses two indices that traverse an array (or two arrays) — typically:
- **Opposite ends**: `left = 0`, `right = n - 1`, moving toward each other (sorted arrays, palindromes).
- **Same direction (fast/slow)**: both start at 0; one moves faster (linked-list cycles, removing duplicates in-place).

### When to Use
- Input is **sorted** (or you can sort it).
- You need to find a **pair / triplet** with a target sum.
- You want **O(1) extra space** versus a hash map's O(n).

### Why It Works on Sorted Arrays
If `arr[left] + arr[right] < target`, you must increase the sum → move `left++`.
If it's `> target`, move `right--`.
Each pointer moves at most n times → **O(n)** total.

---

## 9. 3Sum

> Given an array `nums`, find **all unique triplets** `(a, b, c)` such that `a + b + c = 0`.

**Example**: `[-1, 0, 1, 2, -1, -4]` → `[[-1, -1, 2], [-1, 0, 1]]`

### Brute Force — O(n³) time
Three nested loops, dedupe with a `Set<List<Integer>>`.

```java
public List<List<Integer>> threeSum(int[] nums) {
    Set<List<Integer>> set = new HashSet<>();
    int n = nums.length;
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++)
            for (int k = j + 1; k < n; k++)
                if (nums[i] + nums[j] + nums[k] == 0) {
                    List<Integer> t = Arrays.asList(nums[i], nums[j], nums[k]);
                    Collections.sort(t);
                    set.add(t);
                }
    return new ArrayList<>(set);
}
```

### Optimal — O(n²) time, O(1) extra space (besides output)
**Insight**: sort the array. For each `i`, run two pointers (`left`, `right`) on the suffix to find pairs that sum to `-nums[i]`.

```java
public List<List<Integer>> threeSum(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> res = new ArrayList<>();
    int n = nums.length;

    for (int i = 0; i < n - 2; i++) {
        if (nums[i] > 0) break;                              // smallest > 0 → no triplet
        if (i > 0 && nums[i] == nums[i - 1]) continue;       // skip duplicate i

        int left = i + 1, right = n - 1;
        while (left < right) {
            int sum = nums[i] + nums[left] + nums[right];
            if (sum == 0) {
                res.add(Arrays.asList(nums[i], nums[left], nums[right]));
                while (left < right && nums[left] == nums[left + 1]) left++;
                while (left < right && nums[right] == nums[right - 1]) right--;
                left++; right--;
            } else if (sum < 0) left++;
            else right--;
        }
    }
    return res;
}
```

**Watch-outs**: skipping duplicates at all three positions (`i`, `left`, `right`).

---

## 10. Container With Most Water

> An array `height` represents vertical lines on the x-axis. Find two lines that, with the x-axis, form a container holding the **most water**.

**Example**: `[1,8,6,2,5,4,8,3,7]` → `49`

### Brute Force — O(n²)
Try every pair, area = `(j - i) * min(h[i], h[j])`.

### Optimal — O(n) time, O(1) space
**Insight**: start with the widest container (`left=0`, `right=n-1`). Moving the **taller** line inward can only decrease area (width drops, height capped by the shorter). So always **move the shorter line inward** — that's the only chance of finding a taller bottleneck.

```java
public int maxArea(int[] height) {
    int left = 0, right = height.length - 1, best = 0;
    while (left < right) {
        int h = Math.min(height[left], height[right]);
        best = Math.max(best, h * (right - left));
        if (height[left] < height[right]) left++;
        else right--;
    }
    return best;
}
```

---

## 11. Trapping Rain Water

> Given non-negative heights representing an elevation map, compute how much **water** can be trapped after raining.

**Example**: `[0,1,0,2,1,0,1,3,2,1,2,1]` → `6`

**Key formula**: water at index `i` = `min(maxLeft[i], maxRight[i]) - height[i]`.

### Brute Force — O(n²)
For each index, scan left and right to find the tallest bar on each side.

### Better — O(n) time, O(n) space
Precompute `maxLeft[]` and `maxRight[]` arrays in two passes.

```java
public int trap(int[] h) {
    int n = h.length;
    if (n == 0) return 0;
    int[] L = new int[n], R = new int[n];
    L[0] = h[0];
    for (int i = 1; i < n; i++) L[i] = Math.max(L[i - 1], h[i]);
    R[n - 1] = h[n - 1];
    for (int i = n - 2; i >= 0; i--) R[i] = Math.max(R[i + 1], h[i]);

    int water = 0;
    for (int i = 0; i < n; i++) water += Math.min(L[i], R[i]) - h[i];
    return water;
}
```

### Optimal — O(n) time, O(1) space (Two Pointers)
**Insight**: maintain `leftMax` and `rightMax` while shrinking from both ends. Whichever side is **shorter** is the bottleneck — its water level is determined by its own max.

```java
public int trap(int[] h) {
    int left = 0, right = h.length - 1;
    int leftMax = 0, rightMax = 0, water = 0;
    while (left < right) {
        if (h[left] < h[right]) {
            if (h[left] >= leftMax) leftMax = h[left];
            else water += leftMax - h[left];
            left++;
        } else {
            if (h[right] >= rightMax) rightMax = h[right];
            else water += rightMax - h[right];
            right--;
        }
    }
    return water;
}
```

---

## 12. Valid Palindrome

> Return `true` if a string is a palindrome considering only **alphanumeric** characters and ignoring case.

**Example**: `"A man, a plan, a canal: Panama"` → `true`

### Brute Force — O(n) time, O(n) space
Build a cleaned string, check `s.equals(new StringBuilder(s).reverse().toString())`.

### Optimal — O(n) time, O(1) space
Two pointers, skip non-alphanumeric characters.

```java
public boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    while (left < right) {
        while (left < right && !Character.isLetterOrDigit(s.charAt(left))) left++;
        while (left < right && !Character.isLetterOrDigit(s.charAt(right))) right--;
        if (Character.toLowerCase(s.charAt(left)) != Character.toLowerCase(s.charAt(right)))
            return false;
        left++; right--;
    }
    return true;
}
```

---

## Topic Summary

| Problem | Key Trick |
|---------|-----------|
| 3Sum | Sort + fix one + two pointers + skip dups |
| Container With Most Water | Move the shorter side |
| Trapping Rain Water | Shorter side = water bottleneck |
| Valid Palindrome | Skip non-alphanumeric, compare lowercase |
