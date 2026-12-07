# 21-days-dsa-streak

> 21 days, 21 GeeksforGeeks Problem of the Day solutions in C++ and JavaScript with approach and complexity notes | #geekstreak × NPCI

![Language](https://img.shields.io/badge/language-C%2B%2B%20%7C%20JavaScript-blue)
![Challenge](https://img.shields.io/badge/challenge-21%20Day%20POTD-green)
![Platform](https://img.shields.io/badge/platform-GeeksforGeeks-2f8d46)
![Progress](https://img.shields.io/badge/progress-9%2F21-orange)

## About

I'm taking part in the **21 Days POTD Challenge by GeeksforGeeks, powered by NPCI** (#geekstreak, #npci). The rule is simple: solve the GeeksforGeeks Problem of the Day every day for 21 consecutive days, with no gaps.

This repo is my public log of that streak. Each day gets one solution file, a short note on the approach, and its time and space complexity. The commit history shows the streak day by day.

**Why I'm doing it:** I'm a B.Tech IT student (SGGSIE&T Nanded) building toward AI/ML and full-stack engineering roles. Strong DSA fundamentals keep the systems I build (RAG pipelines, real-time apps) fast and correct, and daily practice is the most reliable way to build them.

## Progress

| Day | Date | Problem | Topic | Difficulty | Time | Space |
|:---:|:----:|---------|-------|:----------:|:----:|:-----:|
| 1 | 29 Nov 2026 | Minimum Edges Between Two Vertices | Graphs, BFS | Easy | O(V + E) | O(V) |
| 2 | 30 Nov 2026 | Possible Paths Between 2 Vertices | DAG, Topological Sort, DP | Medium | O(V + E) | O(V) |
| 3 | 1 Dec 2026 | Detect Cycle in an Undirected Graph | Graphs, BFS, Cycle Detection | Medium | O(V + E) | O(V) |
| 4 | 2 Dec 2026 | Bipartite Graph | Graphs, BFS, 2-Colouring | Medium | O(V + E) | O(V) |
| 5 | 3 Dec 2026 | M-Coloring Problem | Backtracking, Graph Coloring | Medium | O(V · m^V) | O(V) |
| 6 | 4 Dec 2026 | Detect Cycle in a Directed Graph | Graphs, DFS, Cycle Detection | Medium | O(V + E) | O(V) |
| 7 | 5 Dec 2026 | Strongly Connected Components (Kosaraju's Algorithm) | Graphs, DFS, Kosaraju | Medium | O(V + E) | O(V + E) |
| 8 | 6 Dec 2026 | Ancestor Nodes in DAG | DAG, DFS | Medium | O(V · (V + E)) | O(V²) |
| 9 | 7 Dec 2026 | Shortest Path with at most K Nodes | Graphs, Bellman-Ford, DP | Medium | O((k + 1) · (V + E)) | O(V) |
| 10 | | | | | | |
| 11 | | | | | | |
| 12 | | | | | | |
| 13 | | | | | | |
| 14 | | | | | | |
| 15 | | | | | | |
| 16 | | | | | | |
| 17 | | | | | | |
| 18 | | | | | | |
| 19 | | | | | | |
| 20 | | | | | | |
| 21 | | | | | | |

## Solution notes

### Day 9: Shortest Path with at most K Nodes

**Problem:** Given a weighted directed graph as a list of edges `[u, v, weight]`, a source `src`, a destination `dst` and an integer `k`, find the cheapest cost from `src` to `dst` using at most `k` intermediate nodes. Return `-1` if no such route exists.

**Why not Dijkstra:** Dijkstra always extends the cheapest path found so far, but it does not track how many edges that path used. A cheap path with too many stops can hide the valid one.

**Approach:** Bellman-Ford limited to `k + 1` rounds.
1. At most `k` intermediate nodes means at most `k + 1` edges, so run exactly `k + 1` rounds of edge relaxation.
2. Keep a `dist` array initialised to `INT_MAX`, with `dist[src] = 0`.
3. In each round, copy the array (`temp = dist`). Read values from `dist` and write the improved ones to `temp`.
4. For every edge `u -> v` with weight `wt`, if `dist[u]` is reachable, update `temp[v] = min(temp[v], dist[u] + wt)`.
5. At the end of the round, set `dist = temp`.
6. If `dist[dst]` is still `INT_MAX`, return `-1`. Otherwise return `dist[dst]`.

**Why the copy matters:** Reading from the old array and writing to the copy means each round extends paths by exactly one edge. Without it, one round could chain several relaxations together and silently break the stop limit.

**Connection to Day 1:** Day 1 was an unweighted shortest path solved with BFS. Here the edges have weights and the path has a constraint, so a different algorithm is needed.

**Where it is used:** Flight and travel search with a limit on connections, network routing with a hop limit (the idea behind TTL), and logistics routes with a cap on transfers.

**Complexity:** O((k + 1) · (V + E)) time (k + 1 rounds, each copying the array and scanning every edge), O(V) space.

**Result:** 1130 / 1130 test cases passed on the first attempt.

```cpp
class Solution {
public:
    int findCheapestCost(int V, vector<vector<int>>& edges, int src, int dst, int k) {

        vector<int> dist(V, INT_MAX);
        dist[src] = 0;

        // At most k intermediate nodes means at most k+1 edges
        for(int i = 0; i <= k; i++) {

            vector<int> temp = dist;

            for(auto edge : edges) {

                int u = edge[0];
                int v = edge[1];
                int wt = edge[2];

                if(dist[u] != INT_MAX) {
                    temp[v] = min(temp[v], dist[u] + wt);
                }
            }

            dist = temp;
        }

        if(dist[dst] == INT_MAX)
            return -1;

        return dist[dst];
    }
};
```

### Day 8: Ancestor Nodes in DAG

**Problem:** Given a directed acyclic graph (DAG), return for every node the list of all nodes that can reach it (its ancestors), in ascending order.

**Approach:** DFS from every node.
1. For each node `i`, run a DFS that marks every node reachable from `i`.
2. Every reachable node `j` with `j != i` gets `i` added to its ancestor list.
3. Looping `i` from `0` to `n - 1` means each list is built in ascending order, so no extra sorting is needed.
4. Reset the visited array before each run.

**Where it is used:** Impact analysis in build systems ("what does this package depend on, directly or indirectly?"), git history (which commits are ancestors of a release), and role or permission inheritance.

**Complexity:** O(V · (V + E)) time, O(V²) space in the worst case because the output itself can hold that many entries.

**Result:** 265 / 265 test cases passed on the first attempt.

### Day 7: Strongly Connected Components (Kosaraju's Algorithm)

**Problem:** Given a directed graph as an adjacency list, count its strongly connected components (SCCs). An SCC is a maximal group of vertices in which every vertex can reach every other vertex.

**Approach:** Kosaraju's algorithm, in three steps.
1. **First DFS on the original graph.** Visit every unvisited vertex, and push a vertex onto a stack when its DFS finishes. The stack now holds vertices in order of finish time.
2. **Reverse the graph.** Build the transpose graph by flipping every edge `i -> it` into `it -> i`.
3. **Second DFS on the reversed graph.** Reset the visited array, then pop vertices from the stack. Each time the popped vertex is unvisited, start a DFS from it on the reversed graph and increase the count by one. That DFS visits exactly one SCC.

**Why it works:** Reversing every edge does not change which vertices belong to the same SCC, but it flips the edges that run between different SCCs. Processing vertices in decreasing finish time means each DFS on the reversed graph can only reach vertices inside its own component and cannot leak into another one.

**Connection to earlier days:** If every SCC is shrunk into a single node, the resulting graph is always a DAG, the same structure used on Day 2. Cycle detection (Day 6) says a loop exists, and SCCs say exactly which vertices are trapped in it.

**Where it is used:** Finding tightly connected communities in directed networks, collapsing circular dependencies so build order can be computed, and grouping mutually recursive code in compilers and static analysis.

**Complexity:** O(V + E) time, O(V + E) space (the reversed graph plus the visited array, stack and recursion).

**Result:** 1126 / 1126 test cases passed (second attempt).

```cpp
class Solution {
public:

    void dfs(int node, vector<vector<int>>& adj,
             vector<int>& vis, stack<int>& st) {

        vis[node] = 1;

        for (auto it : adj[node]) {
            if (!vis[it]) {
                dfs(it, adj, vis, st);
            }
        }

        st.push(node);
    }

    void dfs2(int node, vector<vector<int>>& adj,
              vector<int>& vis) {

        vis[node] = 1;

        for (auto it : adj[node]) {
            if (!vis[it]) {
                dfs2(it, adj, vis);
            }
        }
    }

    int countSCC(vector<vector<int>>& adj) {

        int n = adj.size();

        vector<int> vis(n, 0);
        stack<int> st;

        // Step 1: First DFS
        for (int i = 0; i < n; i++) {
            if (!vis[i]) {
                dfs(i, adj, vis, st);
            }
        }

        // Step 2: Reverse graph
        vector<vector<int>> rev(n);

        for (int i = 0; i < n; i++) {
            for (auto it : adj[i]) {
                rev[it].push_back(i);
            }
        }

        fill(vis.begin(), vis.end(), 0);

        // Step 3: Count SCC
        int count = 0;

        while (!st.empty()) {

            int node = st.top();
            st.pop();

            if (!vis[node]) {
                count++;
                dfs2(node, rev, vis);
            }
        }

        return count;
    }
};
```

### Day 6: Detect Cycle in a Directed Graph

**Problem:** Given a directed graph with `V` vertices as an adjacency list, return `true` if it contains a cycle, otherwise `false`.

**Why the Day 3 approach fails here:** In an undirected graph, "visited and not my parent" signals a cycle. In a directed graph that rule is wrong, because a node can be reached through two different branches (a diamond shape) without any cycle.

**Approach:** DFS with two arrays.
1. `vis[]` marks every node that has been visited at any point in the search.
2. `pathVis[]` marks only the nodes on the current recursion path.
3. For each neighbour of the current node:
   - if it is unvisited, recurse into it, and return `true` if that recursion finds a cycle;
   - if it is already on the current path (`pathVis[neighbor]`), there is a back edge, so a cycle exists. Return `true`.
4. When leaving a node, reset `pathVis[node] = 0`, so a finished branch is never mistaken for part of the current path.
5. Start a DFS from every unvisited vertex so that disconnected components are covered.

**Why it works:** A directed cycle exists exactly when DFS reaches a node that is still on its own recursion path. Nodes that were visited but have already finished cannot close a cycle.

**Where it is used:** Circular imports and dependency loops in build tools and package managers, deadlock detection (a cycle in a wait-for graph), and circular references in workflows and task pipelines.

**Complexity:** O(V + E) time, O(V) space for the two arrays and the recursion stack.

**Result:** 1123 / 1123 test cases passed (second attempt).

```cpp
class Solution {
  public:

    bool dfs(int node, vector<vector<int>>& adj,
             vector<int>& vis, vector<int>& pathVis) {

        vis[node] = 1;
        pathVis[node] = 1;

        for (auto neighbor : adj[node]) {

            if (!vis[neighbor]) {
                if (dfs(neighbor, adj, vis, pathVis))
                    return true;
            }
            else if (pathVis[neighbor]) {
                return true;
            }
        }

        pathVis[node] = 0;
        return false;
    }

    bool isCyclic(vector<vector<int>> &adj) {

        int V = adj.size();

        vector<int> vis(V, 0);
        vector<int> pathVis(V, 0);

        for (int i = 0; i < V; i++) {

            if (!vis[i]) {
                if (dfs(i, adj, vis, pathVis))
                    return true;
            }
        }

        return false;
    }
};
```

### Day 5: M-Coloring Problem

**Problem:** Given an undirected graph as an adjacency list and an integer `m`, determine whether every vertex can be coloured with at most `m` colours so that no two adjacent vertices share a colour.

**Approach:** Backtracking.
1. Keep a `color` array initialised to `0` (uncoloured).
2. Colour vertices one at a time, starting from vertex `0`. For the current vertex, try every colour from `1` to `m`.
3. `isSafe()` checks that no neighbour of the vertex already has that colour.
4. If the colour is safe, assign it and recurse to the next vertex.
5. If the recursion fails, undo the choice (`color[node] = 0`) and try the next colour. This undo step is the backtracking.
6. When `node == n`, every vertex has a valid colour, so return `true`. If no colour works for a vertex, return `false` for that branch.

**Connection to Day 4:** Checking for 2 colours (bipartite) is solvable in O(V + E) with BFS. For `m >= 3` the problem is NP-complete, so no known algorithm is guaranteed to be fast on every input, and backtracking is the standard approach.

**Where it is used:** Timetable and exam scheduling, register allocation in compilers, frequency assignment for towers and Wi-Fi channels.

**Complexity:** O(V · m^V) time in the worst case (m choices per vertex, plus the safety check), O(V) space for the colour array and recursion depth.

**Result:** 365 / 365 test cases passed on the first attempt.

```cpp
class Solution {
public:

    bool isSafe(int node, int col, vector<int>& color,
                vector<vector<int>>& adj) {

        for (int neighbor : adj[node]) {

            if (color[neighbor] == col) {
                return false;
            }
        }

        return true;
    }

    bool solve(int node, int n, int m,
               vector<int>& color,
               vector<vector<int>>& adj) {

        // All nodes are colored
        if (node == n) {
            return true;
        }

        // Try all m colors
        for (int col = 1; col <= m; col++) {

            if (isSafe(node, col, color, adj)) {

                color[node] = col;

                if (solve(node + 1, n, m, color, adj)) {
                    return true;
                }

                // Backtracking
                color[node] = 0;
            }
        }

        return false;
    }

    bool graphColoring(vector<vector<int>>& adj, int m) {

        int n = adj.size();

        vector<int> color(n, 0);

        return solve(0, n, m, color, adj);
    }
};
```

### Day 4: Bipartite Graph

**Problem:** Given an undirected graph as an adjacency list, return `true` if it is bipartite, meaning its vertices can be split into two groups so that every edge joins a vertex from one group to a vertex in the other.

**Approach:** BFS 2-colouring.
1. Keep a `color` array initialised to `-1` (uncoloured).
2. For every uncoloured vertex, colour it `0` and push it into a queue. Starting from every uncoloured vertex also covers disconnected components.
3. Pop a node. For each neighbour:
   - if it is uncoloured, give it the opposite colour, `1 - color[node]`, and push it;
   - if it already has the same colour as `node`, two adjacent vertices share a group, so return `false`.
4. If every component is coloured without a clash, return `true`.

**Why it works:** A graph is bipartite exactly when it can be 2-coloured. BFS gives each vertex a colour based on its distance from the start, and a clash means an odd-length cycle exists, which a bipartite graph cannot contain.

**Where it is used:** Matching problems (users to items, workers to jobs), scheduling-conflict checks, and validating two-sided relationship models.

**Complexity:** O(V + E) time, O(V) space.

**Result:** 1120 / 1120 test cases passed.

```cpp
class Solution {
public:
    bool isBipartite(vector<vector<int>> &adj) {
        int n = adj.size();
        vector<int> color(n, -1);
        queue<int> q;

        for (int i = 0; i < n; i++) {
            if (color[i] == -1) {
                color[i] = 0;
                q.push(i);

                while (!q.empty()) {
                    int node = q.front();
                    q.pop();

                    for (auto neighbor : adj[node]) {
                        if (color[neighbor] == -1) {
