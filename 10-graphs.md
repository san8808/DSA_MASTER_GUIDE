# 10 — Graphs

> Graphs are the **densest** topic on this list. The good news: 90% of graph problems boil down to
> **DFS, BFS, Union-Find, Topological Sort, or Dijkstra**. Master those five and you're set.

## Patterns Covered

1. [Graph Representations](#1-graph-representations)
2. [DFS — Depth-First Search](#2-dfs)
3. [BFS — Breadth-First Search](#3-bfs)
4. [Topological Sort](#4-topological-sort)
5. [Union-Find (Disjoint Set Union)](#5-union-find)
6. [Shortest Path](#6-shortest-path)
   - 6.1 Dijkstra (non-negative weights)
   - 6.2 Bellman-Ford (handles negative weights, detects neg cycles)
   - 6.3 Floyd-Warshall (all pairs)
   - 6.4 0-1 BFS (Deque)
7. [Minimum Spanning Tree](#7-minimum-spanning-tree)
   - 7.1 Kruskal (Union-Find)
   - 7.2 Prim (Heap)
8. [Cycle Detection](#8-cycle-detection)
9. [Connected Components / Bipartite Check](#9-connected-components--bipartite)

---

## 1. Graph Representations

### Adjacency List (most common)

```java
// Adjacency List: Standard sparse-graph representation; each vertex stores a list of neighbors
// Space: O(V + E) | Build: O(V + E)
int n = 5;
List<List<Integer>> adj = new ArrayList<>();
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
adj.get(u).add(v);
adj.get(v).add(u);     // undirected
```

### Weighted Adjacency List

```java
// Weighted Adjacency List: Each entry stores {neighbor, weight} — used by Dijkstra/Bellman-Ford/Prim
// Space: O(V + E) | Build: O(V + E)
List<List<int[]>> adj = new ArrayList<>();      // each entry: {neighbor, weight}
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
adj.get(u).add(new int[]{v, w});
```

### Adjacency Matrix

```java
// Adjacency Matrix: Dense representation where g[u][v] is the edge weight (or sentinel for none)
// Space: O(V^2) | Edge query: O(1)
int[][] g = new int[n][n];     // g[u][v] = weight (or 0/Integer.MAX_VALUE)
```

**Rule of thumb:** Use a list for sparse graphs, a matrix only when `n ≤ ~500`.

---

## 2. DFS

### 2.1 DFS Template (Recursive)

```java
// DFS (Recursive Template): Visit u, mark it, then recurse into every unvisited neighbor
// Time: O(V + E) | Space: O(V) recursion stack
public void dfs(int u, List<List<Integer>> adj, boolean[] visited) {
    visited[u] = true;
    for (int v : adj.get(u)) {
        if (!visited[v]) dfs(v, adj, visited);
    }
}
```

### 2.2 DFS on Grid (4-directional)

```java
// LC 200 - Number of Islands: Count groups of connected '1' cells in a grid (4-directional)
// Time: O(m * n) | Space: O(m * n) recursion worst case
private static final int[][] DIRS = {{-1,0},{1,0},{0,-1},{0,1}};

public int numIslands(char[][] grid) {
    int count = 0, m = grid.length, n = grid[0].length;
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (grid[i][j] == '1') {
                count++;
                dfsGrid(grid, i, j);
            }
    return count;
}
private void dfsGrid(char[][] g, int r, int c) {
    if (r < 0 || r >= g.length || c < 0 || c >= g[0].length || g[r][c] != '1') return;
    g[r][c] = '0';                       // mark visited (in place)
    for (int[] d : DIRS) dfsGrid(g, r + d[0], c + d[1]);
}
```

**Mnemonic — "DFS = recursion + visited[]"**. Always check visited BEFORE recursing.

### 2.3 DFS Iterative (when recursion depth might overflow)

```java
// DFS (Iterative): Stack-based traversal; useful when recursion depth could blow the call stack
// Time: O(V + E) | Space: O(V)
public void dfsIter(int start, List<List<Integer>> adj, boolean[] visited) {
    Deque<Integer> stack = new ArrayDeque<>();
    stack.push(start);
    while (!stack.isEmpty()) {
        int u = stack.pop();
        if (visited[u]) continue;
        visited[u] = true;
        for (int v : adj.get(u)) if (!visited[v]) stack.push(v);
    }
}
```

### Practice — DFS

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Number of Islands | Medium | Amazon, FB, MSFT | [LC 200](https://leetcode.com/problems/number-of-islands/) |
| 2 | Max Area of Island | Medium | Amazon, FB | [LC 695](https://leetcode.com/problems/max-area-of-island/) |
| 3 | Flood Fill | Easy | Amazon | [LC 733](https://leetcode.com/problems/flood-fill/) |
| 4 | Pacific Atlantic Water Flow | Medium | Google, Amazon | [LC 417](https://leetcode.com/problems/pacific-atlantic-water-flow/) |
| 5 | Surrounded Regions | Medium | Amazon, Google | [LC 130](https://leetcode.com/problems/surrounded-regions/) |
| 6 | Clone Graph | Medium | Amazon, FB, MSFT | [LC 133](https://leetcode.com/problems/clone-graph/) |
| 7 | Number of Connected Components | Medium | Amazon | [LC 323](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) |
| 8 | Word Search | Medium | Amazon, MSFT | [LC 79](https://leetcode.com/problems/word-search/) |

---

## 3. BFS

### 3.1 BFS Template (Queue)

```java
// BFS (Template): Level-by-level traversal using a queue; mark visited on enqueue
// Time: O(V + E) | Space: O(V)
public void bfs(int start, List<List<Integer>> adj, int n) {
    boolean[] visited = new boolean[n];
    Queue<Integer> q = new ArrayDeque<>();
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
}
```

### 3.2 BFS Shortest Path on Unweighted Graph

```java
// BFS Shortest Path (Unweighted): Minimum number of edges from src to dst in an unweighted graph
// Time: O(V + E) | Space: O(V + E)
public int shortestPath(int n, int[][] edges, int src, int dst) {
    List<List<Integer>> adj = buildGraph(n, edges);
    int[] dist = new int[n];
    Arrays.fill(dist, -1);
    dist[src] = 0;
    Queue<Integer> q = new ArrayDeque<>();
    q.offer(src);
    while (!q.isEmpty()) {
        int u = q.poll();
        if (u == dst) return dist[u];
        for (int v : adj.get(u)) {
            if (dist[v] == -1) {
                dist[v] = dist[u] + 1;
                q.offer(v);
            }
        }
    }
    return -1;
}
private List<List<Integer>> buildGraph(int n, int[][] edges) {
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) { adj.get(e[0]).add(e[1]); adj.get(e[1]).add(e[0]); }
    return adj;
}
```

### 3.3 Multi-source BFS

Useful when the answer is "shortest distance from each cell to **any** source".

```java
// LC 542 - 01 Matrix: For each cell, return its distance to the nearest 0 (multi-source BFS from all zeros)
// Time: O(m * n) | Space: O(m * n)
public int[][] updateMatrix(int[][] mat) {
    int m = mat.length, n = mat[0].length;
    int[][] dist = new int[m][n];
    Queue<int[]> q = new ArrayDeque<>();
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            if (mat[i][j] == 0) q.offer(new int[]{i, j});
            else dist[i][j] = Integer.MAX_VALUE;

    while (!q.isEmpty()) {
        int[] cur = q.poll();
        for (int[] d : DIRS) {
            int r = cur[0] + d[0], c = cur[1] + d[1];
            if (r < 0 || r >= m || c < 0 || c >= n) continue;
            if (dist[r][c] > dist[cur[0]][cur[1]] + 1) {
                dist[r][c] = dist[cur[0]][cur[1]] + 1;
                q.offer(new int[]{r, c});
            }
        }
    }
    return dist;
}
```

**Mnemonic**: *"Push **all sources** at the start, then BFS as usual."*

### Practice — BFS

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Rotting Oranges | Medium | Amazon, MSFT, Salesforce | [LC 994](https://leetcode.com/problems/rotting-oranges/) |
| 2 | Walls and Gates | Medium | Google, FB | [LC 286](https://leetcode.com/problems/walls-and-gates/) |
| 3 | 01 Matrix | Medium | Amazon, Google | [LC 542](https://leetcode.com/problems/01-matrix/) |
| 4 | Word Ladder | Hard | Amazon, FB | [LC 127](https://leetcode.com/problems/word-ladder/) |
| 5 | Open the Lock | Medium | Google | [LC 752](https://leetcode.com/problems/open-the-lock/) |
| 6 | Shortest Path in Binary Matrix | Medium | Amazon | [LC 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix/) |
| 7 | Snakes and Ladders | Medium | Amazon | [LC 909](https://leetcode.com/problems/snakes-and-ladders/) |
| 8 | Bus Routes | Hard | Google | [LC 815](https://leetcode.com/problems/bus-routes/) |

---

## 4. Topological Sort

### Concept

A linear ordering of vertices in a **DAG** such that for every directed edge `u → v`, `u` appears before `v`.

Two equivalent algorithms:
- **Kahn's (BFS)** — repeatedly remove zero-indegree nodes.
- **DFS + post-order reverse** — finish times in reverse give topo order.

### Kahn's Algorithm (preferred — also detects cycles)

```java
// LC 207 - Course Schedule: Return true if all n courses can be finished given prerequisite pairs (no cycle)
// Time: O(V + E) | Space: O(V + E)
public boolean canFinish(int n, int[][] pre) {
    List<List<Integer>> adj = new ArrayList<>();
    int[] indeg = new int[n];
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] p : pre) { adj.get(p[1]).add(p[0]); indeg[p[0]]++; }

    Queue<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (indeg[i] == 0) q.offer(i);

    int taken = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        taken++;
        for (int v : adj.get(u)) if (--indeg[v] == 0) q.offer(v);
    }
    return taken == n;
}
```

```java
// LC 210 - Course Schedule II: Return any valid course order satisfying the prerequisites, or [] if impossible
// Time: O(V + E) | Space: O(V + E)
public int[] findOrder(int n, int[][] pre) {
    List<List<Integer>> adj = new ArrayList<>();
    int[] indeg = new int[n];
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] p : pre) { adj.get(p[1]).add(p[0]); indeg[p[0]]++; }

    Queue<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (indeg[i] == 0) q.offer(i);

    int[] order = new int[n];
    int idx = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        order[idx++] = u;
        for (int v : adj.get(u)) if (--indeg[v] == 0) q.offer(v);
    }
    return idx == n ? order : new int[0];
}
```

**Mnemonic**: *"Take whoever has no prerequisites, repeat."* If you can't take all → cycle.

### Practice — Topological Sort

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Course Schedule | Medium | Amazon, FB, Google | [LC 207](https://leetcode.com/problems/course-schedule/) |
| 2 | Course Schedule II | Medium | Amazon, FB, MSFT | [LC 210](https://leetcode.com/problems/course-schedule-ii/) |
| 3 | Alien Dictionary | Hard | Amazon, FB, Google | [LC 269](https://leetcode.com/problems/alien-dictionary/) |
| 4 | Minimum Height Trees | Medium | Amazon | [LC 310](https://leetcode.com/problems/minimum-height-trees/) |
| 5 | Sequence Reconstruction | Medium | Google | [LC 444](https://leetcode.com/problems/sequence-reconstruction/) |
| 6 | Parallel Courses | Medium | Amazon | [LC 1136](https://leetcode.com/problems/parallel-courses/) |
| 7 | Find Eventual Safe States | Medium | Google | [LC 802](https://leetcode.com/problems/find-eventual-safe-states/) |

---

## 5. Union-Find (Disjoint Set Union)

### Concept

Maintains a forest of disjoint sets with two ops:
- `find(x)` — return the root of `x`'s set.
- `union(x, y)` — merge the two sets.

With **path compression** and **union by rank**, both ops are essentially `O(α(n)) ≈ O(1)`.

```java
class UnionFind {
    private final int[] parent, rank;
    private int components;

    public UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        components = n;
        for (int i = 0; i < n; i++) parent[i] = i;
    }
    public int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);   // path compression
        return parent[x];
    }
    public boolean union(int x, int y) {
        int rx = find(x), ry = find(y);
        if (rx == ry) return false;                         // already connected
        if (rank[rx] < rank[ry])      parent[rx] = ry;
        else if (rank[rx] > rank[ry]) parent[ry] = rx;
        else { parent[ry] = rx; rank[rx]++; }
        components--;
        return true;
    }
    public int getComponents() { return components; }
}
```

### Example: Number of Provinces

```java
// LC 547 - Number of Provinces: Count connected components in an n×n connectivity matrix using Union-Find
// Time: O(n^2 * α(n)) | Space: O(n)
public int findCircleNum(int[][] isConnected) {
    int n = isConnected.length;
    UnionFind uf = new UnionFind(n);
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++)
            if (isConnected[i][j] == 1) uf.union(i, j);
    return uf.getComponents();
}
```

### When to use Union-Find vs DFS

- **Use Union-Find** when edges arrive incrementally (online), or for **MST (Kruskal)**, or for
  *connectivity queries*.
- **Use DFS/BFS** when the graph is given upfront and you just need to traverse.

### Practice — Union Find

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Number of Provinces | Medium | Amazon, MSFT | [LC 547](https://leetcode.com/problems/number-of-provinces/) |
| 2 | Redundant Connection | Medium | Amazon | [LC 684](https://leetcode.com/problems/redundant-connection/) |
| 3 | Accounts Merge | Medium | Amazon, FB | [LC 721](https://leetcode.com/problems/accounts-merge/) |
| 4 | Number of Islands II | Hard | Google, FB | [LC 305](https://leetcode.com/problems/number-of-islands-ii/) |
| 5 | Most Stones Removed with Same Row or Column | Medium | Amazon | [LC 947](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/) |
| 6 | Satisfiability of Equality Equations | Medium | Google | [LC 990](https://leetcode.com/problems/satisfiability-of-equality-equations/) |
| 7 | Smallest String With Swaps | Medium | FB | [LC 1202](https://leetcode.com/problems/smallest-string-with-swaps/) |
| 8 | Graph Valid Tree | Medium | Amazon | [LC 261](https://leetcode.com/problems/graph-valid-tree/) |

---

## 6. Shortest Path

### 6.1 Dijkstra (non-negative weights, single source)

```java
// Dijkstra (Single Source, Non-Negative Weights): Shortest distances from src using a min-heap with lazy stale-entry skip
// Time: O((V + E) log V) | Space: O(V + E)
public int[] dijkstra(int n, List<List<int[]>> adj, int src) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[src] = 0;
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);     // {node, distSoFar}
    pq.offer(new int[]{src, 0});
    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        int u = cur[0], d = cur[1];
        if (d > dist[u]) continue;            // stale entry — skip
        for (int[] e : adj.get(u)) {
            int v = e[0], w = e[1];
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.offer(new int[]{v, dist[v]});
            }
        }
    }
    return dist;
}
```

**Mnemonic**: *"Greedy BFS by distance, with a min-heap."*

Complexity: `O((V + E) log V)` with binary heap.

### 6.2 Bellman-Ford (handles negative weights)

```java
// Bellman-Ford (Handles Negative Weights): Relax every edge V-1 times; one more relax detects a negative cycle
// Time: O(V * E) | Space: O(V)
public int[] bellmanFord(int n, int[][] edges, int src) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[src] = 0;
    for (int i = 0; i < n - 1; i++) {                // V-1 relaxations
        for (int[] e : edges) {
            int u = e[0], v = e[1], w = e[2];
            if (dist[u] != Integer.MAX_VALUE && dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
            }
        }
    }
    // optional: detect negative cycle by trying one more relaxation
    return dist;
}
```

### 6.3 Floyd-Warshall (all pairs, dense)

```java
// Floyd-Warshall (All Pairs Shortest Path): DP over an intermediate vertex k for every (i, j) pair
// Time: O(V^3) | Space: O(V^2)
public int[][] floydWarshall(int n, int[][][] edges) {
    int[][] d = new int[n][n];
    for (int[] row : d) Arrays.fill(row, 1_000_000_000);
    for (int i = 0; i < n; i++) d[i][i] = 0;
    for (int[] e : edges[0]) d[e[0]][e[1]] = Math.min(d[e[0]][e[1]], e[2]);

    for (int k = 0; k < n; k++)
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++)
                if (d[i][k] + d[k][j] < d[i][j])
                    d[i][j] = d[i][k] + d[k][j];
    return d;
}
```

`O(n³)`. Useful for small `n ≤ 400`.

### 6.4 0-1 BFS (Deque) — Dijkstra alternative when edge weights are 0 or 1

```java
// 0-1 BFS: Dijkstra alternative when edge weights are only 0 or 1; use a deque (push front for 0, back for 1)
// Time: O(V + E) | Space: O(V)
public int zeroOneBFS(int n, List<List<int[]>> adj, int src, int dst) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[src] = 0;
    Deque<Integer> dq = new ArrayDeque<>();
    dq.offer(src);
    while (!dq.isEmpty()) {
        int u = dq.pollFirst();
        for (int[] e : adj.get(u)) {
            int v = e[0], w = e[1];
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                if (w == 0) dq.offerFirst(v);
                else        dq.offerLast(v);
            }
        }
    }
    return dist[dst];
}
```

### Practice — Shortest Path

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Network Delay Time | Medium | Amazon, FB | [LC 743](https://leetcode.com/problems/network-delay-time/) |
| 2 | Cheapest Flights Within K Stops | Medium | Amazon, MSFT | [LC 787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) |
| 3 | Path with Maximum Probability | Medium | Amazon | [LC 1514](https://leetcode.com/problems/path-with-maximum-probability/) |
| 4 | Path with Minimum Effort | Medium | FB | [LC 1631](https://leetcode.com/problems/path-with-minimum-effort/) |
| 5 | Swim in Rising Water | Hard | Google | [LC 778](https://leetcode.com/problems/swim-in-rising-water/) |
| 6 | The Maze II | Medium | Amazon | [LC 505](https://leetcode.com/problems/the-maze-ii/) |
| 7 | Find the City With the Smallest Number of Neighbors at a Threshold Distance | Medium | Amazon | [LC 1334](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/) |

---

## 7. Minimum Spanning Tree

### 7.1 Kruskal's (Union-Find)

Sort edges by weight, then add each edge if it connects two different components.

```java
// Kruskal's MST: Sort edges by weight and union endpoints; an edge joins the tree iff it connects two components
// Time: O(E log E) | Space: O(V)
public int kruskalMST(int n, int[][] edges) {
    Arrays.sort(edges, (a, b) -> a[2] - b[2]);
    UnionFind uf = new UnionFind(n);
    int total = 0;
    for (int[] e : edges) {
        if (uf.union(e[0], e[1])) total += e[2];
    }
    return total;
}
```

### 7.2 Prim's (Heap)

Grow the tree from one vertex; at each step add the cheapest edge to a new vertex.

```java
// Prim's MST: Grow the tree from vertex 0 using a min-heap of crossing edges
// Time: O((V + E) log V) | Space: O(V + E)
public int primMST(int n, List<List<int[]>> adj) {
    boolean[] inMST = new boolean[n];
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
    pq.offer(new int[]{0, 0});
    int total = 0, taken = 0;
    while (!pq.isEmpty() && taken < n) {
        int[] cur = pq.poll();
        if (inMST[cur[0]]) continue;
        inMST[cur[0]] = true;
        total += cur[1];
        taken++;
        for (int[] e : adj.get(cur[0]))
            if (!inMST[e[0]]) pq.offer(new int[]{e[0], e[1]});
    }
    return total;
}
```

### Practice — MST

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Min Cost to Connect All Points | Medium | Amazon | [LC 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/) |
| 2 | Connecting Cities With Minimum Cost | Medium | Amazon | [LC 1135](https://leetcode.com/problems/connecting-cities-with-minimum-cost/) |
| 3 | Optimize Water Distribution in a Village | Hard | Amazon, Google | [LC 1168](https://leetcode.com/problems/optimize-water-distribution-in-a-village/) |
| 4 | Critical Connections (Tarjan's bridges) | Hard | Amazon, FB | [LC 1192](https://leetcode.com/problems/critical-connections-in-a-network/) |

---

## 8. Cycle Detection

### Undirected — Union-Find

```java
// Cycle Detection (Undirected, Union-Find): Union endpoints of each edge — if both are already connected, there is a cycle
// Time: O(E * α(V)) | Space: O(V)
public boolean hasCycle(int n, int[][] edges) {
    UnionFind uf = new UnionFind(n);
    for (int[] e : edges) {
        if (!uf.union(e[0], e[1])) return true;     // both already in same component
    }
    return false;
}
```

### Directed — DFS with 3 colors (white/gray/black)

```java
// Cycle Detection (Directed, 3-Color DFS): A back edge to a gray (on-stack) vertex means there is a cycle
// Time: O(V + E) | Space: O(V + E)
private List<List<Integer>> adj;
private int[] color;

public boolean hasCycleDirected(int n, int[][] edges) {
    adj = new ArrayList<>();
    color = new int[n];                         // 0=white, 1=gray, 2=black
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) adj.get(e[0]).add(e[1]);
    for (int i = 0; i < n; i++) if (color[i] == 0 && dfsCycle(i)) return true;
    return false;
}
private boolean dfsCycle(int u) {
    color[u] = 1;                                // gray = on current path
    for (int v : adj.get(u)) {
        if (color[v] == 1) return true;          // back edge → cycle
        if (color[v] == 0 && dfsCycle(v)) return true;
    }
    color[u] = 2;                                // done
    return false;
}
```

**Mnemonic**: *"Gray = on current path. If you hit a gray vertex, you've found a cycle."*

### Practice — Cycle Detection

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Course Schedule | Medium | Amazon | [LC 207](https://leetcode.com/problems/course-schedule/) |
| 2 | Redundant Connection | Medium | Amazon | [LC 684](https://leetcode.com/problems/redundant-connection/) |
| 3 | Redundant Connection II (directed) | Hard | Google | [LC 685](https://leetcode.com/problems/redundant-connection-ii/) |
| 4 | Find Eventual Safe States | Medium | Google | [LC 802](https://leetcode.com/problems/find-eventual-safe-states/) |
| 5 | Critical Connections | Hard | Amazon | [LC 1192](https://leetcode.com/problems/critical-connections-in-a-network/) |

---

## 9. Connected Components / Bipartite

### Connected Components — DFS or Union-Find (covered above)

### Bipartite Check (2-coloring with BFS)

```java
// LC 785 - Is Graph Bipartite?: Return true if the graph can be 2-colored so no edge connects same-color vertices
// Time: O(V + E) | Space: O(V)
public boolean isBipartite(int[][] graph) {
    int n = graph.length;
    int[] color = new int[n];                    // 0=uncolored, 1, -1
    for (int i = 0; i < n; i++) {
        if (color[i] != 0) continue;
        Queue<Integer> q = new ArrayDeque<>();
        q.offer(i);
        color[i] = 1;
        while (!q.isEmpty()) {
            int u = q.poll();
            for (int v : graph[u]) {
                if (color[v] == 0) { color[v] = -color[u]; q.offer(v); }
                else if (color[v] == color[u]) return false;
            }
        }
    }
    return true;
}
```

### Practice — Components / Bipartite

| # | Problem | Difficulty | Companies | Link |
|---|---------|:---------:|-----------|------|
| 1 | Number of Connected Components | Medium | Amazon, FB | [LC 323](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) |
| 2 | Is Graph Bipartite? | Medium | FB | [LC 785](https://leetcode.com/problems/is-graph-bipartite/) |
| 3 | Possible Bipartition | Medium | FB | [LC 886](https://leetcode.com/problems/possible-bipartition/) |
| 4 | Number of Operations to Make Network Connected | Medium | Amazon | [LC 1319](https://leetcode.com/problems/number-of-operations-to-make-network-connected/) |

---

## Topic Summary

```
"Explore everything"                  → DFS or BFS
"Shortest # of edges (unweighted)"    → BFS
"Shortest distance (weights ≥ 0)"     → Dijkstra
"Negative weights"                    → Bellman-Ford
"All pairs shortest path"             → Floyd-Warshall
"Connected components / online union" → Union-Find
"Build order / dependency"            → Topological Sort (Kahn or DFS post-order)
"Min cost to connect all"             → MST (Kruskal/Prim)
"2-color"                             → Bipartite BFS
"Detect cycle in directed graph"      → 3-color DFS or Topo Sort failure
```

**Top time-management tip:** When you see a graph problem, decide in 30 seconds:
1. Weighted? → Dijkstra/Bellman-Ford. Else → BFS.
2. Need ordering? → Topological Sort.
3. Need connectivity / merging? → Union-Find.
4. Need to enumerate paths? → DFS + backtracking.

---

> Next: [`11-trie.md`](./11-trie.md) — fast prefix queries.
