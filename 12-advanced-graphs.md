# Topic 12: Advanced Graphs (MST)

## Theory

### Minimum Spanning Tree (MST)
For a connected weighted undirected graph, an MST is a subset of edges that:
- Connects all vertices (it's a spanning tree)
- Has **minimum total weight**

A tree on `V` vertices has exactly `V - 1` edges.

### Two Classic Algorithms

| | Kruskal's | Prim's |
|---|-----------|--------|
| Idea | Sort edges; add the cheapest that doesn't create a cycle | Grow tree from a vertex; add cheapest edge to outside |
| Data structure | Union-Find | Min-heap |
| Time | O(E log E) | O(E log V) |
| Best for | Sparse graphs, edge list given | Dense graphs, adjacency list |

### Other Advanced Topics (Good to Know)
- **Dijkstra**: shortest path, non-negative weights, O((V+E) log V) with min-heap.
- **Bellman-Ford**: shortest path, allows negative edges, detects negative cycles, O(V × E).
- **Floyd-Warshall**: all-pairs shortest path, O(V³).
- **Tarjan's / Kosaraju's**: strongly connected components.
- **Bridges & articulation points**: Tarjan's algorithm.

---

## 52. Min Cost to Connect All Points

> Given an array of 2-D points, return the **minimum cost** to connect all points where cost = Manhattan distance `|x1 - x2| + |y1 - y2|`. (i.e., classic MST problem)

### Brute Force — O(n³)
Generate all `O(n²)` edges, sort, run Kruskal. Same time, just inefficient I/O.

### Optimal A — Prim's Algorithm, O(n² log n)

```java
public int minCostConnectPoints(int[][] points) {
    int n = points.length;
    boolean[] inMST = new boolean[n];
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);  // {cost, node}
    pq.offer(new int[]{0, 0});

    int total = 0, count = 0;
    while (!pq.isEmpty() && count < n) {
        int[] cur = pq.poll();
        int cost = cur[0], u = cur[1];
        if (inMST[u]) continue;
        inMST[u] = true;
        total += cost;
        count++;
        for (int v = 0; v < n; v++) {
            if (!inMST[v]) {
                int w = Math.abs(points[u][0] - points[v][0]) + Math.abs(points[u][1] - points[v][1]);
                pq.offer(new int[]{w, v});
            }
        }
    }
    return total;
}
```

### Optimal B — Kruskal's Algorithm, O(n² log n)

```java
public int minCostConnectPoints(int[][] points) {
    int n = points.length;
    List<int[]> edges = new ArrayList<>();    // {cost, u, v}
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++) {
            int w = Math.abs(points[i][0] - points[j][0]) + Math.abs(points[i][1] - points[j][1]);
            edges.add(new int[]{w, i, j});
        }
    edges.sort((a, b) -> a[0] - b[0]);

    DSU dsu = new DSU(n);
    int total = 0, used = 0;
    for (int[] e : edges) {
        if (dsu.union(e[1], e[2])) {
            total += e[0];
            if (++used == n - 1) break;
        }
    }
    return total;
}

class DSU {
    int[] parent, rank;
    DSU(int n) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
    }
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);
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

---

## Topic Summary

| Algorithm | Use |
|-----------|-----|
| Prim's MST | Heap-based, grow from a vertex |
| Kruskal's MST | Sort edges + Union-Find |

### Decision Guide
- **Few edges (sparse)** → Kruskal's (just sort the edge list).
- **Many edges (dense)** → Prim's with adjacency matrix is O(V²), often beats Kruskal.
- **Online edges** → Kruskal-style, since you can process them as they come.
