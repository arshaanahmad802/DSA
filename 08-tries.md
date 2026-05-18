# Topic 8: Tries (Prefix Trees)

## Theory

A **Trie** (pronounced "try") is a tree where each edge is labeled by a character. A path from root to a marked node spells a stored word.

```
              root
             / | \
            a  b  c
           /
          p
         /
        p
       / \
      l   *      → "app" is a word ending here
     /
    e *
                  → "apple" too
```

### Why Tries?
- **Insert / search / startsWith**: O(L) where L = word length (independent of how many words are stored).
- **Memory-efficient prefix sharing** vs. storing every word as a string.

### Standard Implementation

```java
class TrieNode {
    TrieNode[] children = new TrieNode[26];   // 'a'..'z'
    boolean isEnd = false;
}
```

For larger alphabets (Unicode, mixed case), use `Map<Character, TrieNode>`.

---

## 37. Implement Trie (Prefix Tree)

> Implement `insert(word)`, `search(word)` (exact), `startsWith(prefix)`.

### Optimal — O(L) per operation

```java
class Trie {
    private final TrieNode root = new TrieNode();

    public void insert(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) node.children[idx] = new TrieNode();
            node = node.children[idx];
        }
        node.isEnd = true;
    }

    public boolean search(String word) {
        TrieNode node = traverse(word);
        return node != null && node.isEnd;
    }

    public boolean startsWith(String prefix) {
        return traverse(prefix) != null;
    }

    private TrieNode traverse(String s) {
        TrieNode node = root;
        for (char c : s.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) return null;
            node = node.children[idx];
        }
        return node;
    }

    private static class TrieNode {
        TrieNode[] children = new TrieNode[26];
        boolean isEnd = false;
    }
}
```

---

## 38. Design Add and Search Word (`.` Wildcard)

> Support `addWord(word)` and `search(word)` where `word` may contain `.` matching **any** letter.

### Insight
For a `.`, we must try **all 26** children at that level — DFS recursion.

### Optimal — O(L) for add, O(26^d × L) worst-case for search (where d = number of dots; usually small)

```java
class WordDictionary {
    private final TrieNode root = new TrieNode();

    public void addWord(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (node.children[idx] == null) node.children[idx] = new TrieNode();
            node = node.children[idx];
        }
        node.isEnd = true;
    }

    public boolean search(String word) {
        return dfs(word, 0, root);
    }

    private boolean dfs(String word, int i, TrieNode node) {
        if (node == null) return false;
        if (i == word.length()) return node.isEnd;
        char c = word.charAt(i);
        if (c == '.') {
            for (TrieNode child : node.children) {
                if (dfs(word, i + 1, child)) return true;
            }
            return false;
        }
        return dfs(word, i + 1, node.children[c - 'a']);
    }

    private static class TrieNode {
        TrieNode[] children = new TrieNode[26];
        boolean isEnd = false;
    }
}
```

---

## 39. Word Search II

> Given a 2-D board of letters and a list of words, find **all words** that exist on the board (sequences of adjacent cells, each cell used at most once per word).

**Example**:
```
board = [['o','a','a','n'],
         ['e','t','a','e'],
         ['i','h','k','r'],
         ['i','f','l','v']]
words = ["oath","pea","eat","rain"]
→ ["oath","eat"]
```

### Brute Force — O(W × M × N × 4^L)
For each word, run DFS from every cell. Hugely redundant when many words share prefixes.

### Optimal — Trie + DFS, O(M × N × 4^L)
**Insight**: build a trie of all `words`. Then DFS the board **once**; at each cell, descend into the trie. When you hit a `isEnd` node, record the word. Multiple words share the same DFS branches.

```java
class Solution {
    public List<String> findWords(char[][] board, String[] words) {
        TrieNode root = new TrieNode();
        for (String w : words) {
            TrieNode node = root;
            for (char c : w.toCharArray()) {
                int idx = c - 'a';
                if (node.children[idx] == null) node.children[idx] = new TrieNode();
                node = node.children[idx];
            }
            node.word = w;
        }

        List<String> res = new ArrayList<>();
        for (int i = 0; i < board.length; i++) {
            for (int j = 0; j < board[0].length; j++) {
                dfs(board, i, j, root, res);
            }
        }
        return res;
    }

    private void dfs(char[][] board, int i, int j, TrieNode node, List<String> res) {
        char c = board[i][j];
        if (c == '#' || node.children[c - 'a'] == null) return;
        node = node.children[c - 'a'];

        if (node.word != null) {
            res.add(node.word);
            node.word = null;            // dedupe
        }

        board[i][j] = '#';                // mark visited
        if (i > 0)                    dfs(board, i - 1, j, node, res);
        if (i < board.length - 1)     dfs(board, i + 1, j, node, res);
        if (j > 0)                    dfs(board, i, j - 1, node, res);
        if (j < board[0].length - 1)  dfs(board, i, j + 1, node, res);
        board[i][j] = c;
    }

    private static class TrieNode {
        TrieNode[] children = new TrieNode[26];
        String word = null;               // store full word at terminal node
    }
}
```

**Optimization**: prune the trie while DFS — when a node has no children left after returning, you can `null` it out so future DFS skips it.

---

## Topic Summary

| Problem | Trick |
|---------|-------|
| Implement Trie | 26-child node + `isEnd` flag |
| Word Dictionary (`.`) | DFS over all children when wildcard |
| Word Search II | Build trie of words, DFS the board once |
