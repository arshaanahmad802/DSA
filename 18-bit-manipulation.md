# Topic 18: Bit Manipulation

## Theory

Numbers are stored in binary. Bit tricks let you do certain things in O(1) that would otherwise be O(n).

### The Operators

| Op | Symbol | Effect | Example |
|----|--------|--------|---------|
| AND | `&` | 1 iff both are 1 | `6 & 3 = 2` (110 & 011 = 010) |
| OR  | `\|`  | 1 iff either is 1 | `6 \| 3 = 7` |
| XOR | `^`  | 1 iff different | `6 ^ 3 = 5` |
| NOT | `~`  | flip all bits | `~5 = -6` (two's complement) |
| Left shift | `<<` | multiply by 2 | `5 << 1 = 10` |
| Right shift | `>>` (arith), `>>>` (logical) | divide by 2 | `-8 >> 1 = -4`, `-8 >>> 1 = huge` |

### Common Idioms

| Goal | Code |
|------|------|
| Test if bit `k` is set | `(x >> k) & 1` |
| Set bit `k` | `x \| (1 << k)` |
| Clear bit `k` | `x & ~(1 << k)` |
| Toggle bit `k` | `x ^ (1 << k)` |
| Check if power of 2 | `x > 0 && (x & (x - 1)) == 0` |
| Drop lowest set bit | `x & (x - 1)` |
| Isolate lowest set bit | `x & -x` |
| Count set bits | `Integer.bitCount(x)` |

### XOR Properties (very useful)
- `a ^ a = 0`
- `a ^ 0 = a`
- XOR is commutative and associative.
- → "Find the unique element where every other appears twice": just XOR all together.

---

## 74. Number of 1 Bits (Hamming Weight)

> Return the number of `1` bits in the binary representation of an unsigned integer.

### Brute Force — O(32)
Check each of 32 bits.

```java
public int hammingWeight(int n) {
    int count = 0;
    for (int i = 0; i < 32; i++) {
        if ((n & (1 << i)) != 0) count++;
    }
    return count;
}
```

### Optimal — O(k) where k = number of set bits (Brian Kernighan)
**Insight**: `n & (n - 1)` clears the **lowest set bit**.

```java
public int hammingWeight(int n) {
    int count = 0;
    while (n != 0) {
        n &= (n - 1);          // drop lowest 1
        count++;
    }
    return count;
}
```

**Trivia**: in Java, `Integer.bitCount(int)` does this in hardware.

---

## 75. Counting Bits

> Given `n`, return an array `ans` of length `n + 1` where `ans[i]` = number of `1` bits in `i`.

**Example**: `n = 5` → `[0, 1, 1, 2, 1, 2]`

### Brute Force — O(n × 32)
For each `i`, count bits.

### Optimal — O(n) DP

**Insight**: `bits(i) = bits(i >> 1) + (i & 1)`.
Why? Right-shifting drops the LSB; bringing back `i & 1` accounts for it.

```java
public int[] countBits(int n) {
    int[] ans = new int[n + 1];
    for (int i = 1; i <= n; i++) {
        ans[i] = ans[i >> 1] + (i & 1);
    }
    return ans;
}
```

**Alternate recurrence**: `bits(i) = bits(i & (i - 1)) + 1` — each `i` is one more than its "predecessor with the lowest 1 dropped".

---

## Bonus 1: Missing Number

> Given an array containing `n` distinct numbers from `0..n` (one missing), find the missing one. **O(1) extra space**.

### Optimal — O(n) with XOR
**Insight**: XOR the array with `[0..n]`. Pairs cancel; the missing number remains.

```java
public int missingNumber(int[] nums) {
    int xor = nums.length;
    for (int i = 0; i < nums.length; i++) {
        xor ^= i ^ nums[i];
    }
    return xor;
}
```

### Alternative — Sum formula
`sum(0..n) - sum(nums)`. Watch out for overflow with very large n.

---

## Bonus 2: Reverse Bits

> Reverse the bits of a 32-bit unsigned integer.

### Optimal — O(32)

```java
public int reverseBits(int n) {
    int result = 0;
    for (int i = 0; i < 32; i++) {
        result = (result << 1) | (n & 1);
        n >>>= 1;                                  // unsigned right shift!
    }
    return result;
}
```

**Why `>>>` not `>>`?** In Java, `>>` is arithmetic (preserves sign). For bit reversal, we want logical/zero-fill.

---

## Topic Summary

| Problem | Trick |
|---------|-------|
| Number of 1 Bits | `n &= (n - 1)` to drop lowest set bit |
| Counting Bits | `bits[i] = bits[i >> 1] + (i & 1)` |
| Missing Number | XOR everything with `[0..n]` |
| Reverse Bits | Bit-by-bit shift; use `>>>` |

### Other Bit Problems Worth Knowing

| Problem | Idea |
|---------|------|
| **Single Number** (others in pairs) | XOR all → result |
| **Single Number II** (others in triples) | Bitwise counters mod 3 |
| **Sum of Two Integers (no `+`)** | `sum = a ^ b`; `carry = (a & b) << 1`; loop |
| **Subsets via bitmask** | For `i` in `[0, 1<<n)`, bits of `i` define inclusion |
| **Power of Two** | `n > 0 && (n & (n - 1)) == 0` |
| **Power of Four** | Power of two AND `(n & 0x55555555) != 0` |
