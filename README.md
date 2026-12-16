# 21-days-dsa-streak

> 21 days, 21 GeeksforGeeks Problem of the Day solutions in C++ and JavaScript with approach and complexity notes | #geekstreak × NPCI

![Language](https://img.shields.io/badge/language-C%2B%2B%20%7C%20JavaScript-blue)
![Challenge](https://img.shields.io/badge/challenge-21%20Day%20POTD-green)
![Platform](https://img.shields.io/badge/platform-GeeksforGeeks-2f8d46)
![Progress](https://img.shields.io/badge/progress-18%2F21-orange)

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
| 10 | 8 Dec 2026 | Minimum Spanning Tree | Graphs, Prim's Algorithm, Greedy | Medium | O(E log E) | O(V + E) |
| 11 | 9 Dec 2026 | Minimum Weight Cycle | Graphs, Dijkstra | Hard | O(E² log V) | O(V + E) |
| 12 | 10 Dec 2026 | Shortest Cycle | Graphs, BFS | Hard | O(V · (V + E)) | O(V) |
| 13 | 11 Dec 2026 | Diameter of a Graph | Graphs, BFS, Trees | Medium | O(V + E) | O(V) |
| 14 | 12 Dec 2026 | Minimum Height Roots | Trees, BFS, Topological Sort | Medium | O(V + E) | O(V) |
| 15 | 13 Dec 2026 | Length of Longest Cycle in a Graph | Graphs, Functional Graph, Cycle Detection | Hard | O(V) | O(V) |
| 16 | 14 Dec 2026 | Kill Captain America | Graphs, SCC, Kosaraju, Condensation DAG | Hard | O(V + E) | O(V + E) |
| 17 | 15 Dec 2026 | Level of Nodes | Graphs, BFS | Medium | O(V + E) | O(V) |
| 18 | 16 Dec 2026 | Euler Circuit and Path | Graphs, DFS, Euler's Theorem | Medium | O(V + E) | O(V) |
| 19 | | | | | | |
| 20 | | | | | | |
| 21 | | | | | | |

## Solution notes

### Day 18: Euler Circuit and Path

**Problem:** Given an undirected graph as an adjacency list, decide whether it has an Euler circuit (a walk that uses every edge exactly once and returns to its start), an Euler path (a walk that uses every edge exactly once and ends somewhere else), or neither. The function returns `2` for a circuit, `1` for a path and `0` for neither.

**Key idea:** Euler's theorem. There is no need to search for the walk. Two conditions are enough to decide.

**Approach:** Degree parity plus one connectivity check.
1. Go through every vertex. Skip vertices with no edges. Remember the first vertex that has edges as `start`, and count the vertices whose degree is odd (`odd`).
2. If no vertex has any edge (`start == -1`), return `2`.
3. Run one DFS from `start`. Then check every vertex that has edges: if any of them was not reached, the edges are split across separate components, so return `0`.
4. If `odd == 0`, return `2` (Euler circuit).
5. If `odd == 2`, return `1` (Euler path).
6. Otherwise return `0`.

**Why it works:** Each time a walk passes through a vertex, it uses one edge to enter and one to leave, so the edges at that vertex pair up. Only the start and the end of a walk can be left with an odd count. A circuit has the same start and end, so no vertex is odd. A path has two different ends, so exactly two vertices are odd. Isolated vertices never matter, which is why the connectivity check only looks at vertices that have edges.

**Connection to earlier days:** Earlier in the streak the structure of the input decided the cost (trees, one outgoing edge, SCCs). Here a single property, the parity of degrees, decides the answer. It also connects to Day 5: asking for a walk through every *edge* once is a linear check, while asking for a walk through every *vertex* once (the Hamiltonian path) is NP-complete.

**Where it is used:** Route planning where every street must be covered (street sweepers, snow ploughs, postal rounds), DNA fragment assembly using Euler paths on de Bruijn graphs, and drawing or plotting circuits without lifting the pen.

**Complexity:** O(V + E) time (one scan of the degrees plus one DFS), O(V) space for the visited array and recursion.

**Result:** 231 / 231 test cases passed on the first attempt.

```cpp
class Solution {
  public:
    void dfs(int node, vector<vector<int>>& adj, vector<int>& vis) {
        vis[node] = 1;

        for (int v : adj[node]) {
            if (!vis[v]) {
                dfs(v, adj, vis);
            }
        }
    }

    int isEulerCircuit(vector<vector<int>>& adj) {
        int n = adj.size();

        int odd = 0;
        int start = -1;

        for (int i = 0; i < n; i++) {
            if (adj[i].size() > 0) {
                if (start == -1)
                    start = i;

                if (adj[i].size() % 2 != 0)
                    odd++;
            }
        }

        // All vertices have degree 0
        if (start == -1)
            return 2;

        // Check connectivity
        vector<int> vis(n, 0);
        dfs(start, adj, vis);

        for (int i = 0; i < n; i++) {
            if (adj[i].size() > 0 && !vis[i])
                return 0;
        }

        if (odd == 0)
            return 2;

        if (odd == 2)
            return 1;

        return 0;
    }
};
```

### Day 17: Level of Nodes

**Problem:** Given a graph as an adjacency list and a node `x`, find the level of `x` when the traversal starts from node `0`. Return `-1` if `x` cannot be reached.

**Key observation:** The level of a node is its shortest distance, counted in edges, from the source. When every edge counts the same, BFS finds that distance without any extra machinery.

**Approach:** BFS with the level carried in the queue.
1. Push `(0, 0)` (node, level) into the queue and mark node `0` visited.
2. Pop `(node, level)`. If `node == x`, return `level` immediately.
3. Otherwise, for every unvisited neighbour, mark it visited when it enters the queue and push `(neighbour, level + 1)`.
4. If the queue empties without reaching `x`, return `-1`.

**Why it works:** BFS explores the graph level by level, so the first time it reaches `x` is guaranteed to be by a shortest route. Marking a node visited when it is pushed (not when it is popped) stops it from being queued twice.

**Connection to Day 1:** This is Day 1 with the source fixed at node `0` instead of a node `u`. Several later days (12 and 14) were BFS in disguise too.

**Where it is used:** Degrees of separation in social networks, minimum-hop routing in unweighted networks, crawl depth in web crawlers, and level-order traversal of trees.

**Complexity:** O(V + E) time (each node is queued once and each edge is checked once), O(V) space.

**Result:** 1131 / 1131 test cases passed on the first attempt.

```cpp
class Solution {
public:
    int nodeLevel(vector<vector<int>>& adj, int x) {

        int n = adj.size();

        vector<int> visited(n, 0);
        queue<pair<int, int>> q;

        q.push({0, 0});
        visited[0] = 1;

        while (!q.empty()) {

            int node = q.front().first;
            int level = q.front().second;
            q.pop();

            if (node == x) {
                return level;
            }

            for (int neighbour : adj[node]) {

                if (!visited[neighbour]) {
                    visited[neighbour] = 1;
                    q.push({neighbour, level + 1});
                }
            }
        }

        return -1;
    }
};
```

### Day 16: Kill Captain America

**Problem:** Given `n` rooms and a list of one-way gates `[u, v]`, count the rooms that can be reached from every other room. Return `0` if no such room exists.

**Key observation:** A room is reachable from every other room exactly when it lies in the one strongly connected component (SCC) that no gate leads out of, and only when that component is the *only* one of its kind.

**Approach:** Kosaraju's SCC, then look for sink components.
1. **First DFS** on the original graph from every unvisited room, recording vertices in `order` as each DFS finishes.
2. **Reverse the graph.** Build `rev` by flipping every gate `u -> v` into `v -> u`.
3. **Second DFS** on `rev`, taking vertices in reverse finish order. Each DFS labels one SCC (`comp[u] = id`) and counts its size, stored in `sz[id]`.
4. **Find sink components.** Shrinking every SCC to a single node gives a DAG. Go through every gate `u -> v`: if `comp[u] != comp[v]`, then `comp[u]` has an edge leaving it, so mark `hasOut[comp[u]] = true`.
5. Count the components with no outgoing edge.
6. If there is exactly **one** sink component, return its size. If there are two or more, return `0`.

**Why it works:** Every path in the condensed DAG ends in a sink. With a single sink, every room eventually flows into it, so each room in that sink is reachable from all others. With two or more sinks, the rooms of one can never reach the other, so no room is reachable from everywhere.

**Connection to earlier days:** Day 7 gave the Kosaraju algorithm and Day 2 gave the DAG structure. Today combined them: collapse the cycles with SCCs, then reason on the DAG that is left.

**Where it is used:** Finding the final stable state of a workflow or state machine, spotting dead-end groups in dependency and routing graphs, and web-graph analysis, where sink components trap traffic.

**Complexity:** O(V + E) time (two DFS passes plus one scan of the edges), O(V + E) space for the graph, its reverse and the helper arrays.

**Result:** 1131 / 1131 test cases passed (3 attempts).

```cpp
class Solution {
public:
    void dfs1(int u, vector<vector<int>>& adj,
              vector<bool>& vis, vector<int>& order) {

        vis[u] = true;

        for(int v : adj[u]) {
            if(!vis[v])
                dfs1(v, adj, vis, order);
        }

        order.push_back(u);
    }

    void dfs2(int u, vector<vector<int>>& rev,
              vector<bool>& vis, vector<int>& comp,
              int id, int& sz) {

        vis[u] = true;
        comp[u] = id;
        sz++;

        for(int v : rev[u]) {
            if(!vis[v])
                dfs2(v, rev, vis, comp, id, sz);
        }
    }

    int reachableRooms(int n, vector<vector<int>>& gates) {

        vector<vector<int>> adj(n + 1), rev(n + 1);

        for(auto &e : gates) {
            int u = e[0];
            int v = e[1];

            adj[u].push_back(v);
            rev[v].push_back(u);
        }

        vector<bool> vis(n + 1, false);
        vector<int> order;

        // First pass
        for(int i = 1; i <= n; i++) {
            if(!vis[i])
                dfs1(i, adj, vis, order);
        }

        // Second pass
        fill(vis.begin(), vis.end(), false);

        vector<int> comp(n + 1, -1);
        vector<int> sz;

        int id = 0;

        for(int i = n - 1; i >= 0; i--) {
            int u = order[i];

            if(!vis[u]) {
                int cnt = 0;

                dfs2(u, rev, vis, comp, id, cnt);

                sz.push_back(cnt);
                id++;
            }
        }

        // Find sink SCCs
        vector<bool> hasOut(id, false);

        for(auto &e : gates) {
            int u = e[0];
            int v = e[1];

            if(comp[u] != comp[v]) {
                hasOut[comp[u]] = true;
            }
        }

        int sink = -1;
        int sinkCount = 0;

        for(int i = 0; i < id; i++) {
            if(!hasOut[i]) {
                sink = i;
                sinkCount++;
            }
        }

        // Multiple sink SCCs means no room is reachable
        // from every other room.
        if(sinkCount != 1)
            return 0;

        return sz[sink];
    }
};
```

### Day 15: Length of Longest Cycle in a Graph

**Problem:** Given a directed graph as an adjacency list in which every node has at most one outgoing edge, find the length of the longest cycle. Return `-1` if the graph has no cycle.

**Key observation:** If every node points to at most one next node, then from any start you can only follow a single path. It either ends at a dead end or runs into a node that was already seen.

**Approach:** Walk the path and stamp each node.
1. Keep two arrays: `vis[node]` holds the ID of the walk that first reached the node (`i + 1` for the walk that started at node `i`), and `depth[node]` holds the step number at which that walk reached it.
2. For every unvisited start node `i`, follow the single outgoing edge `adj[node][0]` step by step. Stamp each node with `vis[node] = i + 1` and `depth[node] = d`, then increase `d`. Stop at a dead end (`-1`) or at a node that is already stamped.
3. If the walk stopped on a node whose stamp equals the current walk ID (`vis[node] == i + 1`), it has come back to itself, so a cycle was found. Its length is `d - depth[node]`.
4. If the walk stopped on a node stamped by an earlier walk, that part was already explored and creates no new cycle.
5. Keep the maximum length found, or return `-1` if no cycle exists.

**Why the walk ID matters:** It tells a cycle closed by the current walk apart from a path that merely joins an older, already-explored one. It also removes the need for the reset step that Day 6's `pathVis` array required.

**Connection to earlier days:** Day 12 had cycles in a general graph and needed O(V · (V + E)). Days 13 and 14 had trees and dropped to O(V + E). Here the limit of one outgoing edge per node brings the cost down to O(V). The structure of the input decided the cost every time.

**Where it is used:** Detecting loops in linked structures and pointer chains, finding cycles in state machines where each state has one next state, and spotting repeating sequences produced by iterating a function (the idea behind cycle detection in pseudo-random generators).

**Complexity:** O(V) time (every node is walked exactly once), O(V) space.

**Result:** 295 / 295 test cases passed on the first attempt.

```cpp
class Solution {
public:
    int longestCycle(vector<vector<int>>& adj) {
        int n = adj.size();

        vector<int> vis(n, 0);
        vector<int> depth(n, 0);

        int ans = -1;

        for (int i = 0; i < n; i++) {
            if (vis[i]) continue;

            int node = i;
            int d = 1;

            while (node != -1 && !vis[node]) {
                vis[node] = i + 1;
                depth[node] = d++;

                if (adj[node].empty())
                    node = -1;
                else
                    node = adj[node][0];
            }

            if (node != -1 && vis[node] == i + 1) {
                ans = max(ans, d - depth[node]);
            }
        }

        return ans;
    }
};
```

### Day 14: Minimum Height Roots

**Problem:** Given a tree as an adjacency list, find every node that, when chosen as the root, gives the minimum possible tree height.

**The naive way:** Try every node as the root and measure the height with a BFS. That costs O(V²).

**Approach:** Peel the tree from the outside in, one layer of leaves at a time.
1. If there is only one node, return `{0}`.
2. Compute every node's degree and push all leaves (degree 1) into a queue.
3. While more than 2 nodes remain, remove the current layer of leaves: subtract the layer size from the remaining count, and for each removed leaf lower its neighbours' degrees.
4. A neighbour whose degree drops to 1 has become a leaf, so push it for the next layer.
5. When 2 or fewer nodes remain, the queue holds exactly those nodes. They are the answer. Sort them before returning.

**Why it works:** The best root sits in the middle of the tree. A tree has either one center or two, and trimming leaves layer by layer walks straight inward to them. The center is the middle of the longest path (see Day 13), so the minimum height is about half the diameter, rounded up.

**Connection to Day 2:** The queue-and-degree technique is the same as Kahn's topological sort. Here it runs on an undirected tree and peels from the leaves.

**Where it is used:** Choosing the best hub or root server in a tree-shaped network to minimise worst-case latency, finding the most central node in a hierarchy, and placing a broadcast source so a message reaches everyone in the fewest hops.

**Complexity:** O(V + E) time (each node and edge is handled once; the final sort covers at most 2 nodes), O(V) space.

**Result:** 235 / 235 test cases passed (second attempt).

```cpp
class Solution {
public:
    vector<int> minHeightRoot(vector<vector<int>>& adj) {

        int n = adj.size();

        if (n == 1) return {0};

        vector<int> degree(n);
        queue<int> q;

        for (int i = 0; i < n; i++) {
            degree[i] = adj[i].size();

            if (degree[i] == 1) {
                q.push(i);
            }
        }

        int remaining = n;

        while (remaining > 2) {

            int sz = q.size();
            remaining -= sz;

            for (int i = 0; i < sz; i++) {

                int node = q.front();
                q.pop();

                for (int nei : adj[node]) {

                    degree[nei]--;

                    if (degree[nei] == 1) {
                        q.push(nei);
                    }
                }
            }
        }

        vector<int> ans;

        while (!q.empty()) {
            ans.push_back(q.front());
            q.pop();
        }

        sort(ans.begin(), ans.end());

        return ans;
    }
};
```

### Day 13: Diameter of a Graph

**Problem:** Given an undirected graph as an adjacency list, find its diameter: the longest shortest path between any two nodes, measured in edges. For a graph with several components, return the largest diameter among them.

**The naive way:** Run a BFS from every node and take the largest distance. That costs O(V · (V + E)), the same as Day 12.

**Approach:** Double BFS.
1. Run a BFS from any unvisited node `i`. It returns the farthest node it reaches and marks the whole component as visited.
2. That farthest node is one end of a longest path.
3. Run a second BFS from the farthest node, using a fresh distance array. The largest distance it finds is the diameter of this component.
4. Repeat for every unvisited node, so each connected component gets its own pair of BFS runs, and keep the maximum.

**Why it works:** In a graph without cycles (a tree or a forest), the farthest node from any starting point is always an endpoint of some longest path, so a BFS from there finds the other end. This relies on the graph having no cycles. With cycles the trick can undercount, and a BFS from every node would be needed.

**Connection to Day 12:** Day 12 had cycles, so it needed a BFS from every vertex. Here the structure has no cycles, and that one fact brings the cost down from O(V · (V + E)) to O(V + E).

**Where it is used:** Worst-case communication delay in a tree-shaped network, the maximum distance between two points in a hierarchy (an org chart or a file system), and latency planning for tree-based routing and broadcast.

**Complexity:** O(V + E) time (each BFS visits every node and edge of its component at most twice), O(V) space.

**Result:** 1124 / 1124 test cases passed (second attempt).

```cpp
class Solution {
public:

    pair<int, int> bfs(int src, vector<vector<int>>& adj,
                       vector<int>& vis) {
