# Topic 11: Graphs

## Theory

A **Graph** `G = (V, E)` is a set of vertices `V` connected by edges `E`. Edges may be:
- **Directed** (one-way) or **undirected** (two-way)
- **Weighted** (edge has a number) or **unweighted**

### Representations

| Representation | Space | Edge query | Best for |
|----------------|-------|------------|----------|
| Adjacency Matrix | O(V²) | O(1) | Dense graphs |
| Adjacency List | O(V + E) | O(deg) | Sparse graphs (most interview problems) |

```java
List<List<Integer>> adj = new ArrayList<>();
for (int i = 0; i < V; i++) adj.add(new ArrayList<>());
adj.get(u).add(v);
adj.get(v).add(u);   // for undirected
```

### Traversals

#### BFS — finds shortest path in **unweighted** graphs

```java
Queue<Integer> q = new ArrayDeque<>();
boolean[] visited = new boolean[V];
q.offer(start);
visited[start] = true;
while (!q.isEmpty()) {
    int u = q.poll();
    for (int v : adj.get(u)) {
        if (!visited[v]) {
            visited[v] = true;
            q.offer(v);
        }
    }
}
```

#### DFS — recursive

```java
void dfs(int u, boolean[] visited, List<List<Integer>> adj) {
    visited[u] = true;
    for (int v : adj.get(u)) {
        if (!visited[v]) dfs(v, visited, adj);
    }
}
```

### Grid Graphs
A 2-D grid is an **implicit graph**: cell `(r, c)` is connected to its 4 (or 8) neighbors.

```java
int[][] DIRS = {{1,0}, {-1,0}, {0,1}, {0,-1}};
for (int[] d : DIRS) {
    int nr = r + d[0], nc = c + d[1];
    if (nr >= 0 && nr < m && nc >= 0 && nc < n) { /* visit */ }
}
```

### Topological Sort
For a **DAG**: a linear ordering where every edge `u → v` means `u` comes before `v`.
- **Kahn's algorithm (BFS)**: repeatedly remove nodes with in-degree 0.
- **DFS-based**: post-order traversal, reverse the result.

### Cycle Detection
- **Undirected**: visited + parent tracking, OR Union-Find.
- **Directed**: 3-color DFS (white/gray/black), gray-on-stack means cycle.

### Union-Find (Disjoint Set Union)
Tracks connected components.

```java
class DSU {
    int[] parent, rank;
    DSU(int n) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
    }
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);   // path compression
        return parent[x];
    }
    boolean union(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false;
        if (rank[px] < rank[py]) parent[px] = py;
        else if (rank[px] > rank[py]) parent[py] = px;
        else { parent[py] = px; rank[px]++; }
        return true;
    }
}
```

Near O(1) amortized per operation.

---

## 44. Number of Islands

> Count islands in a grid where `'1'` = land, `'0'` = water (4-directional connectivity).

### Optimal — DFS / BFS, O(m × n)

```java
public int numIslands(char[][] grid) {
    int count = 0, m = grid.length, n = grid[0].length;
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (grid[i][j] == '1') {
                count++;
                dfs(grid, i, j);
            }
    return count;
}

private void dfs(char[][] g, int i, int j) {
    if (i < 0 || j < 0 || i >= g.length || j >= g[0].length || g[i][j] != '1') return;
    g[i][j] = '0';                                  // sink the island
    dfs(g, i + 1, j); dfs(g, i - 1, j);
    dfs(g, i, j + 1); dfs(g, i, j - 1);
}
```

**Alternate solutions**: BFS, or Union-Find (better when grid is read-only or for dynamic islands).

---

## 45. Clone Graph

> Given a reference to a node in a connected, undirected graph, return a **deep copy**.

### Insight
Use a `Map<Node, Node>` from original → clone to avoid revisiting and preserve the structure (handle cycles).

### Optimal — DFS, O(V + E)

```java
public Node cloneGraph(Node node) {
    if (node == null) return null;
    Map<Node, Node> map = new HashMap<>();
    return dfs(node, map);
}

private Node dfs(Node node, Map<Node, Node> map) {
    if (map.containsKey(node)) return map.get(node);
    Node clone = new Node(node.val);
    map.put(node, clone);
    for (Node nb : node.neighbors) clone.neighbors.add(dfs(nb, map));
    return clone;
}
```

---

## 46. Pacific Atlantic Water Flow

> An `m × n` matrix represents heights. Water flows from a cell to a 4-neighbor of equal or **lower** height. Return all cells from which water can flow to **both** the Pacific (top/left) and Atlantic (bottom/right).

### Brute Force — O((m × n)²)
For each cell, BFS/DFS to check if it reaches both oceans.

### Optimal — O(m × n) (Reverse BFS/DFS)
**Insight**: instead of starting from each cell, start from the **ocean borders** and walk to higher (or equal) cells. Cells reached from both ocean searches are the answer.

```java
public List<List<Integer>> pacificAtlantic(int[][] h) {
    int m = h.length, n = h[0].length;
    boolean[][] pac = new boolean[m][n], atl = new boolean[m][n];

    for (int i = 0; i < m; i++) {
        dfs(h, i, 0, pac, Integer.MIN_VALUE);
        dfs(h, i, n - 1, atl, Integer.MIN_VALUE);
    }
    for (int j = 0; j < n; j++) {
        dfs(h, 0, j, pac, Integer.MIN_VALUE);
        dfs(h, m - 1, j, atl, Integer.MIN_VALUE);
    }

    List<List<Integer>> res = new ArrayList<>();
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (pac[i][j] && atl[i][j]) res.add(Arrays.asList(i, j));
    return res;
}

private void dfs(int[][] h, int i, int j, boolean[][] visited, int prev) {
    if (i < 0 || j < 0 || i >= h.length || j >= h[0].length) return;
    if (visited[i][j] || h[i][j] < prev) return;
    visited[i][j] = true;
    dfs(h, i + 1, j, visited, h[i][j]);
    dfs(h, i - 1, j, visited, h[i][j]);
    dfs(h, i, j + 1, visited, h[i][j]);
    dfs(h, i, j - 1, visited, h[i][j]);
}
```

---

## 47. Course Schedule

> `numCourses` and `prerequisites[i] = [a, b]` (must take `b` before `a`). Return `true` if all courses can be finished — i.e., the directed graph has **no cycle**.

### Optimal A — Kahn's Algorithm (BFS), O(V + E)

```java
public boolean canFinish(int numCourses, int[][] prereq) {
    List<List<Integer>> adj = new ArrayList<>();
    int[] indeg = new int[numCourses];
    for (int i = 0; i < numCourses; i++) adj.add(new ArrayList<>());
    for (int[] p : prereq) {
        adj.get(p[1]).add(p[0]);
        indeg[p[0]]++;
    }

    Queue<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < numCourses; i++) if (indeg[i] == 0) q.offer(i);

    int taken = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        taken++;
        for (int v : adj.get(u)) if (--indeg[v] == 0) q.offer(v);
    }
    return taken == numCourses;
}
```

### Optimal B — DFS Cycle Detection (3-color)

```java
public boolean canFinish(int n, int[][] prereq) {
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] p : prereq) adj.get(p[1]).add(p[0]);

    int[] color = new int[n];   // 0=white, 1=gray, 2=black
    for (int i = 0; i < n; i++)
        if (color[i] == 0 && hasCycle(i, adj, color)) return false;
    return true;
}

private boolean hasCycle(int u, List<List<Integer>> adj, int[] color) {
    color[u] = 1;
    for (int v : adj.get(u)) {
        if (color[v] == 1) return true;
        if (color[v] == 0 && hasCycle(v, adj, color)) return true;
    }
    color[u] = 2;
    return false;
}
```

---

## 48. Number of Connected Components in an Undirected Graph

> `n` nodes labeled 0..n-1, list of edges. Return the number of connected components.

### Optimal A — DFS, O(V + E)

```java
public int countComponents(int n, int[][] edges) {
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) {
        adj.get(e[0]).add(e[1]);
        adj.get(e[1]).add(e[0]);
    }

    boolean[] visited = new boolean[n];
    int count = 0;
    for (int i = 0; i < n; i++) {
        if (!visited[i]) { dfs(i, adj, visited); count++; }
    }
    return count;
}

private void dfs(int u, List<List<Integer>> adj, boolean[] visited) {
    visited[u] = true;
    for (int v : adj.get(u)) if (!visited[v]) dfs(v, adj, visited);
}
```

### Optimal B — Union-Find, O(E × α(V))

```java
public int countComponents(int n, int[][] edges) {
    DSU dsu = new DSU(n);
    int components = n;
    for (int[] e : edges) if (dsu.union(e[0], e[1])) components--;
    return components;
}
```

---

## 49. Graph Valid Tree

> Given `n` nodes and a list of edges, return `true` iff the graph is a **valid tree**: connected + no cycle.

### Insight
A valid tree on `n` nodes has **exactly `n - 1` edges** AND is connected. (No-cycle follows automatically given those two.)

### Optimal — Union-Find, O(E × α(V))

```java
public boolean validTree(int n, int[][] edges) {
    if (edges.length != n - 1) return false;
    DSU dsu = new DSU(n);
    for (int[] e : edges) {
        if (!dsu.union(e[0], e[1])) return false;        // cycle
    }
    return true;
}
```

### Alternative — DFS / BFS for cycle + connectivity check.

---

## 50. Alien Dictionary

> Given a list of words sorted in an unknown alphabet, derive any valid character order. Return `""` if invalid.

**Example**: `["wrt","wrf","er","ett","rftt"]` → `"wertf"`

### Insight
Compare consecutive words; the **first differing character** gives an edge `c1 → c2` in a directed graph over letters. Then **topological sort** the letters.

### Optimal — Kahn's Algorithm

```java
public String alienOrder(String[] words) {
    Map<Character, Set<Character>> adj = new HashMap<>();
    Map<Character, Integer> indeg = new HashMap<>();
    for (String w : words) for (char c : w.toCharArray()) indeg.putIfAbsent(c, 0);

    for (int i = 0; i < words.length - 1; i++) {
        String w1 = words[i], w2 = words[i + 1];
        if (w1.length() > w2.length() && w1.startsWith(w2)) return "";   // invalid prefix order
        for (int j = 0; j < Math.min(w1.length(), w2.length()); j++) {
            char a = w1.charAt(j), b = w2.charAt(j);
            if (a != b) {
                adj.computeIfAbsent(a, k -> new HashSet<>());
                if (adj.get(a).add(b)) indeg.merge(b, 1, Integer::sum);
                break;
            }
        }
    }

    Queue<Character> q = new ArrayDeque<>();
    for (var e : indeg.entrySet()) if (e.getValue() == 0) q.offer(e.getKey());

    StringBuilder sb = new StringBuilder();
    while (!q.isEmpty()) {
        char c = q.poll();
        sb.append(c);
        if (adj.containsKey(c)) {
            for (char nb : adj.get(c)) {
                indeg.merge(nb, -1, Integer::sum);
                if (indeg.get(nb) == 0) q.offer(nb);
            }
        }
    }
    return sb.length() == indeg.size() ? sb.toString() : "";   // cycle ⇒ ""
}
```

---

## 51. Word Ladder

> Transform `beginWord` into `endWord`, changing **one letter at a time**, each intermediate word must be in `wordList`. Return the **length of the shortest** transformation sequence (or 0).

**Example**: `begin="hit", end="cog", wordList=["hot","dot","dog","lot","log","cog"]` → `5`

### Insight
This is a shortest-path problem on an unweighted graph where two words are connected if they differ by one letter. **BFS** from `beginWord` finds shortest distance.

To avoid O(n² × L) edge construction, use the **wildcard trick**: precompute, for each word, all patterns like `"h*t"`, `"*ot"`, `"ho*"`. Words sharing a pattern are neighbors.

### Optimal — BFS with wildcard buckets, O(n × L²)

```java
public int ladderLength(String beginWord, String endWord, List<String> wordList) {
    Set<String> dict = new HashSet<>(wordList);
    if (!dict.contains(endWord)) return 0;

    Map<String, List<String>> patterns = new HashMap<>();
    int L = beginWord.length();
    for (String w : dict) {
        for (int i = 0; i < L; i++) {
            String p = w.substring(0, i) + "*" + w.substring(i + 1);
            patterns.computeIfAbsent(p, k -> new ArrayList<>()).add(w);
        }
    }

    Queue<String> q = new ArrayDeque<>();
    Set<String> visited = new HashSet<>();
    q.offer(beginWord);
    visited.add(beginWord);
    int level = 1;

    while (!q.isEmpty()) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            String w = q.poll();
            if (w.equals(endWord)) return level;
            for (int j = 0; j < L; j++) {
                String p = w.substring(0, j) + "*" + w.substring(j + 1);
                for (String nb : patterns.getOrDefault(p, new ArrayList<>())) {
                    if (visited.add(nb)) q.offer(nb);
                }
            }
        }
        level++;
    }
    return 0;
}
```

**Faster optimization**: bidirectional BFS (search from both ends, meet in the middle) cuts effective branching factor.

---

## Topic Summary

| Problem | Approach |
|---------|----------|
| Number of Islands | DFS/BFS to sink each island |
| Clone Graph | DFS + map of original→clone |
| Pacific Atlantic | Reverse DFS from each ocean's border |
| Course Schedule | Topological sort (Kahn) or DFS cycle detection |
| Connected Components | DFS or Union-Find |
| Graph Valid Tree | `edges == n - 1` AND no cycle (Union-Find) |
| Alien Dictionary | Build graph from word pairs, topo sort |
| Word Ladder | BFS with wildcard pattern buckets |
