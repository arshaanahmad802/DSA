# Topic 17: Math & Geometry

## Theory

Most "matrix" problems boil down to **careful indexing**. The two patterns that show up everywhere:

### Rotation by 90° clockwise
Two equivalent ways:
1. **Transpose then reverse rows**.
2. **4-cell swap** in nested loops, layer by layer.

Mapping: cell `(r, c)` → `(c, n-1-r)`.

### Spiral Traversal
Track 4 boundaries (`top`, `bottom`, `left`, `right`); peel one layer per iteration.

### Useful Number Theory (good to know)
| Concept | Formula / Hint |
|---------|----------------|
| GCD | `gcd(a, b) = gcd(b, a%b)` |
| LCM | `a * b / gcd(a, b)` (watch overflow) |
| Sieve of Eratosthenes | O(n log log n) primes up to n |
| Modular inverse | Fermat's little theorem if mod is prime |
| Fast exponentiation | `pow(a, b)` in O(log b) |
| Catalan numbers | `C(2n, n) / (n+1)` — counts BSTs, balanced parens |

---

## 72. Rotate Image

> Rotate an `n × n` 2-D matrix by **90° clockwise, in place**.

**Example**:
```
[[1,2,3],            [[7,4,1],
 [4,5,6],     →       [8,5,2],
 [7,8,9]]             [9,6,3]]
```

### Approach 1 — Transpose + Reverse, O(n²)

```java
public void rotate(int[][] m) {
    int n = m.length;
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            int t = m[i][j];
            m[i][j] = m[j][i];
            m[j][i] = t;
        }
    }
    for (int i = 0; i < n; i++) {
        for (int l = 0, r = n - 1; l < r; l++, r--) {
            int t = m[i][l];
            m[i][l] = m[i][r];
            m[i][r] = t;
        }
    }
}
```

### Approach 2 — Layer-by-Layer 4-Way Swap

```java
public void rotate(int[][] m) {
    int n = m.length;
    for (int layer = 0; layer < n / 2; layer++) {
        int first = layer, last = n - 1 - layer;
        for (int i = first; i < last; i++) {
            int offset = i - first;
            int top = m[first][i];
            m[first][i]              = m[last - offset][first];
            m[last - offset][first]  = m[last][last - offset];
            m[last][last - offset]   = m[i][last];
            m[i][last]               = top;
        }
    }
}
```

---

## 73. Spiral Matrix

> Return all elements of an `m × n` matrix in **spiral order** (clockwise from top-left).

**Example**:
```
[[1,2,3],
 [4,5,6],            →  [1,2,3,6,9,8,7,4,5]
 [7,8,9]]
```

### Optimal — O(m × n)

```java
public List<Integer> spiralOrder(int[][] mat) {
    List<Integer> res = new ArrayList<>();
    if (mat.length == 0) return res;
    int top = 0, bottom = mat.length - 1;
    int left = 0, right = mat[0].length - 1;

    while (top <= bottom && left <= right) {
        for (int j = left; j <= right; j++) res.add(mat[top][j]);
        top++;

        for (int i = top; i <= bottom; i++) res.add(mat[i][right]);
        right--;

        if (top <= bottom) {
            for (int j = right; j >= left; j--) res.add(mat[bottom][j]);
            bottom--;
        }

        if (left <= right) {
            for (int i = bottom; i >= top; i--) res.add(mat[i][left]);
            left--;
        }
    }
    return res;
}
```

**Watch-out**: the inner two `if`-guards prevent **double-traversal** in non-square matrices.

---

## Topic Summary

| Problem | Trick |
|---------|-------|
| Rotate Image | Transpose + row-reverse, or layer-by-layer 4-swap |
| Spiral Matrix | Track `top/bottom/left/right`; guard inner loops to avoid double-rows |
