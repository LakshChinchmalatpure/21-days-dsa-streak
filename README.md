# 21-days-dsa-streak

> 21 days, 21 GeeksforGeeks Problem of the Day solutions in C++ and JavaScript with approach and complexity notes | #geekstreak × NPCI

![Language](https://img.shields.io/badge/language-C%2B%2B%20%7C%20JavaScript-blue)
![Challenge](https://img.shields.io/badge/challenge-21%20Day%20POTD-green)
![Platform](https://img.shields.io/badge/platform-GeeksforGeeks-2f8d46)
![Progress](https://img.shields.io/badge/progress-6%2F21-orange)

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
| 7 | | | | | | |
| 8 | | | | | | |
| 9 | | | | | | |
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
                            color[neighbor] = 1 - color[node];
                            q.push(neighbor);
                        }
                        else if (color[neighbor] == color[node]) {
                            return false;
                        }
                    }
                }
            }
        }
        return true;
    }
};
```

### Day 3: Detect Cycle in an Undirected Graph

**Problem:** Given an undirected graph with `V` vertices as an adjacency list, return `true` if the graph contains a cycle, otherwise `false`.

**The trap:** In an undirected graph every edge works in both directions, so a plain "already visited" check reports a false cycle straight away: from any node you always see the node you just came from.

**Approach:** Breadth-first search that carries `(node, parent)` in the queue.
1. Keep a `vis` array. Mark a node visited when it enters the queue.
2. Push the start node with parent `-1`.
3. Pop `(node, parent)`. For each neighbour `it` of `node`:
   - if `it` is unvisited, mark it visited and push `(it, node)`;
   - if `it` is already visited and `it != parent`, another path reaches it, so a cycle exists. Return `true`.
4. Repeat from every unvisited vertex so that disconnected components are also checked.
5. If no component produces a cycle, return `false`.

**Why it works:** The only visited neighbour a node is allowed to have is the one it was discovered from. Any other visited neighbour means there are two different routes between the same pair of vertices, which is exactly a cycle.

**Complexity:** O(V + E) time, O(V) space.

**Result:** 1121 / 1121 test cases passed on the first attempt.

### Day 2: Possible Paths Between 2 Vertices

**Problem:** Given a directed acyclic graph (DAG) as an adjacency list and two vertices `u` and `v`, count the number of distinct paths from `u` to `v`. Return the answer modulo 10⁹ + 7.

**Why not plain DFS:** A DFS that walks every path one by one does exponential work, because the same sub-paths are explored again and again.

**Approach:** Topological sort (Kahn's algorithm) combined with dynamic programming.
1. Compute the in-degree of every vertex.
2. Set `dp[u] = 1`, because there is exactly one way to reach the start vertex.
3. Push every vertex with in-degree 0 into a queue.
4. Pop a vertex `curr`. For each edge `curr -> next`, do `dp[next] = (dp[next] + dp[curr]) % MOD`, then decrease the in-degree of `next`. When it reaches 0, push `next`.
5. The answer is `dp[v]`.

**Why it works:** A vertex is processed only after all of its predecessors, so by the time `dp[curr]` is used it already holds the full count of paths from `u` to `curr`. Every path is counted once and never re-walked.

**Complexity:** O(V + E) time, O(V) space.

**Result:** 1125 / 1125 test cases passed.

### Day 1: Minimum Edges Between Two Vertices

**Problem:** Given an undirected graph as an adjacency list `adj[][]` and two vertices `u` and `v`, find the minimum number of edges on a path from `u` to `v`. Return `-1` if no path exists.

**Approach:** Breadth-first search from `u`.
1. Keep a `dist` array initialised to `-1`. It stores the shortest distance from `u` and also marks which nodes are already visited.
2. Push `u` into a queue with `dist[u] = 0`.
3. Pop a node. If it is `v`, return its distance. Otherwise push every unvisited neighbour with `dist[neighbour] = dist[node] + 1`.
4. If the queue empties without
