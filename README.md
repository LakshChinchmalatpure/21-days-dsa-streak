# 21-days-dsa-streak

> 21 days, 21 GeeksforGeeks Problem of the Day solutions in C++ and JavaScript with approach and complexity notes | #geekstreak × NPCI

![Language](https://img.shields.io/badge/language-C%2B%2B%20%7C%20JavaScript-blue)
![Challenge](https://img.shields.io/badge/challenge-21%20Day%20POTD-green)
![Platform](https://img.shields.io/badge/platform-GeeksforGeeks-2f8d46)
![Progress](https://img.shields.io/badge/completed-21%2F21-brightgreen)

## About

I took part in the **21 Days POTD Challenge by GeeksforGeeks, powered by NPCI** (#geekstreak, #npci). The rule was simple: solve the GeeksforGeeks Problem of the Day every day for 21 consecutive days, with no gaps.

**Status: completed, 21 / 21 days (29 Nov – 19 Dec 2026), no missed day.**

This repo is my public log of that streak. Each day has one solution file, a short note on the approach, and its time and space complexity. The commit history shows the streak day by day.

**Why I did it:** I'm a B.Tech IT student (SGGSIE&T Nanded) building toward AI/ML and full-stack engineering roles. Strong DSA fundamentals keep the systems I build (RAG pipelines, real-time apps) fast and correct, and daily practice is the most reliable way to build them.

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
| 19 | 17 Dec 2026 | Is it a Tree | Graphs, BFS, Trees | Medium | O(V + E) | O(V + E) |
| 20 | 18 Dec 2026 | Shortest Path in Weighted Undirected Graph | Graphs, Dijkstra, Path Reconstruction | Medium | O((V + E) log V) | O(V + E) |
| 21 | 19 Dec 2026 | Minimize the Heights II | Arrays, Sorting, Greedy | Medium | O(n log n) | O(1) |

## Solution notes

### Day 21: Minimize the Heights II

**Problem:** Given the heights of `n` towers and an integer `k`, every tower must be changed exactly once, either raised by `k` or lowered by `k`. Minimise the difference between the tallest and the shortest tower afterwards. A height may not become negative.

**Key idea:** After sorting, the best choice raises a prefix of the towers and lowers the rest. Only the towers next to the split can become the new minimum or maximum, so each split needs a constant-time check.

**Approach:** Sort, then try every split point.
1. Sort the array.
2. Start with the answer `arr[n - 1] - arr[0]`. This is the result if every tower is changed in the same direction.
3. For each split `i` from `1` to `n - 1`, the towers before `i` go up by `k` and the towers from `i` onwards go down by `k`.
4. Skip the split if `arr[i] - k < 0`, because that tower would have a negative height.
5. The new minimum is `min(arr[0] + k, arr[i] - k)` and the new maximum is `max(arr[i - 1] + k, arr[n - 1] - k)`.
6. Keep the smallest `maximum - minimum` over all splits.

**Why it works:** In sorted order, raising a smaller tower and lowering a taller one can only shrink the gap. Raising a taller tower while lowering a smaller one could only widen it, so the optimal assignment is always a prefix raised and a suffix lowered. Within a split, the extreme values can only come from the first and last towers of each group.

**Connection to earlier days:** This was the first problem of the challenge that was not a graph. Sorting plus one pass replaced the graph traversals, and the same habit applied: find the structure in the input (a sorted order) before choosing an algorithm.

**Where it is used:** Balancing loads or sizes under a fixed adjustment, reducing the spread of values after a uniform shift, and other problems where sorting turns a search over choices into a single pass.

**Complexity:** O(n log n) time (the sort dominates, the pass is O(n)), O(1) extra space.

**Result:** 1115 / 1115 test cases passed (2 attempts).

```cpp
class Solution {
  public:
    int getMinDiff(vector<int> &arr, int k) {
        int n = arr.size();

        sort(arr.begin(), arr.end());

        int ans = arr[n - 1] - arr[0];

        for (int i = 1; i < n; i++) {

            if (arr[i] - k < 0)
                continue;

            int mini = min(arr[0] + k, arr[i] - k);

            int maxi = max(arr[i - 1] + k, arr[n - 1] - k);

            ans = min(ans, maxi - mini);
        }

        return ans;
    }
};
```

### Day 20: Shortest Path in Weighted Undirected Graph

**Problem:** Given a weighted undirected graph, a source `src` and a destination `dest`, return the shortest path as a list of nodes. If several shortest paths tie, return the lexicographically smallest one. Return `[-1]` if there is no path.

**Key idea:** Run Dijkstra from the **destination**, not the source. Then `dist[v]` means "the shortest distance from `v` to the destination", and building the path becomes a simple greedy walk from the source.

**Approach:** Reverse Dijkstra, then a forward walk.
1. Create `dist` (size `n + 1`) filled with infinity, and a min-heap of `{distance, node}`. Set `dist[dest] = 0` and push `{0, dest}`.
2. **Dijkstra from the destination.** Pop the smallest entry, skip it if it is outdated (`d > dist[u]`), and relax every neighbour: if `dist[u] + wt < dist[v]`, update `dist[v]` and push it.
3. If `dist[src]` is still infinity, no path exists, so return `{-1}`.
4. **Build the path.** Start at `src` and add it to the answer. At each node `u`, look at every neighbour `v` that satisfies `dist[u] == wt + dist[v]`. These are the edges that lie on a shortest route. Pick the smallest such `v`, move to it and add it to the answer.
5. Stop when the current node is `dest`.

**Why it works:** Every neighbour that satisfies the equation leads to the same total cost, so choosing the smallest node number at each step never makes the path longer and gives the lexicographically smallest result. Running Dijkstra from the source would give distances in the wrong direction for this walk. This relies on edge weights being positive, so a step can never lead back to an earlier node.

**Connection to earlier days:** Day 1 found shortest distances with BFS when every edge was equal. Day 9 added a limit on stops with Bellman-Ford. Day 11 used Dijkstra inside a loop to find cycles. Today Dijkstra produces the actual route, not just its cost, and the direction it runs in decided how simple the second half became.

**Where it is used:** Route navigation where ties between equal-length routes need a consistent rule, network routing protocols such as OSPF (which run Dijkstra to build routing tables), and reproducible path output in logistics and game pathfinding.

**Complexity:** O((V + E) log V) time (Dijkstra with a min-heap, plus one scan of the neighbours along the path), O(V + E) space for the graph, distance array and heap.

**Result:** 629 / 629 test cases passed on the first attempt.

```cpp
class Solution {
  public:
    vector<int> shortestPath(vector<vector<vector<int>>> &adj, int src, int dest) {

        int n = adj.size();
        long long INF = LLONG_MAX;

        vector<long long> dist(n + 1, INF);

        priority_queue<pair<long long, int>,
        vector<pair<long long, int>>,
        greater<pair<long long, int>>> pq;

        dist[dest] = 0;
        pq.push({0, dest});

        // Dijkstra from destination
        while (!pq.empty()) {

            long long d = pq.top().first;
            int u = pq.top().second;
            pq.pop();

            if (d > dist[u])
                continue;

            for (auto it : adj[u - 1]) {

                int v = it[0];
                int wt = it[1];

                if (dist[u] + wt < dist[v]) {

                    dist[v] = dist[u] + wt;
                    pq.push({dist[v], v});
                }
            }
        }

        if (dist[src] == INF)
            return {-1};

        // Construct lexicographically smallest path
        vector<int> ans;
        int u = src;
        ans.push_back(u);

        while (u != dest) {

            int nextNode = -1;

            for (auto it : adj[u - 1]) {

                int v = it[0];
                int wt = it[1];

                if (dist[u] == wt + dist[v]) {

                    if (nextNode == -1 || v < nextNode)
                        nextNode = v;
                }
            }

            if (nextNode == -1)
                return {-1};

            u = nextNode;
            ans.push_back(u);
        }

        return ans;
    }
};
```

### Day 19: Is it a Tree

**Problem:** Given `V` nodes and a list of undirected edges, decide whether the graph forms a tree.

**Key idea:** A tree is a connected graph with exactly `V - 1` edges. Those two facts together already rule out cycles, so no cycle detection is needed.

**Approach:** BFS for connectivity, plus an edge count.
1. Build the adjacency list from the edge list, adding each edge in both directions.
2. Run a BFS from node `0`, marking nodes visited when they enter the queue, and count how many nodes the BFS reaches.
3. Return `true` only if the count equals `V` (the graph is connected) **and** the number of edges equals `V - 1`.

**Why it works:** Connecting `V` nodes takes at least `V - 1` edges. If the graph is connected and has exactly `V - 1`, there is no spare edge left to close a cycle. A duplicate edge or a self-loop would also use up an edge without connecting anything new, so the graph would then fail the connectivity check.

**Connection to earlier days:** Days 13 and 14 (diameter and minimum height roots) relied on the input being a tree, and Days 3 and 6 were about hunting for cycles. Today checks the property those tree days assumed, without a separate cycle-detection pass. Knowing the right invariant saved a whole algorithm.

**Where it is used:** Validating that a network has no redundant links (loop-free topologies), checking that a file system or org chart is a valid hierarchy, and verifying that a structure has exactly one route between any two points.

**Complexity:** O(V + E) time (one pass to build the graph and one BFS), O(V + E) space for the adjacency list, plus O(V) for the visited array and queue.

**Result:** 1125 / 1125 test cases passed on the first attempt.

```cpp
class Solution {
public:
    bool isTree(int V, vector<vector<int>> &edges) {
        vector<vector<int>> adj(V);

        for (auto e : edges) {
            adj[e[0]].push_back(e[1]);
            adj[e[1]].push_back(e[0]);
        }

        vector<bool> visited(V, false);
        queue<int> q;

        q.push(0);
        visited[0] = true;

        int count = 0;

        while (!q.empty()) {
            int node = q.front();
            q.pop();

            count++;

            for (int x : adj[node]) {
                if (!visited[x]) {
                    visited[x] = true;
                    q.push(x);
                }
            }
        }

        return count == V && edges.size() == V - 1;
    }
};
```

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

        queue<int> q;
        q.push(src);

        vis[src] = 1;

        int farthest = src;
        int maxDist = 0;

        vector<int> dist(adj.size(), -1);
        dist[src] = 0;

        while (!q.empty()) {
            int node = q.front();
            q.pop();

            if (dist[node] > maxDist) {
                maxDist = dist[node];
                farthest = node;
            }

            for (int nei : adj[node]) {
                if (dist[nei] == -1) {
                    dist[nei] = dist[node] + 1;
                    vis[nei] = 1;
                    q.push(nei);
                }
            }
        }

        return {farthest, maxDist};
    }

    int diameter(vector<vector<int>>& adj) {

        int n = adj.size();
        vector<int> vis(n, 0);

        int ans = 0;

        for (int i = 0; i < n; i++) {

            if (!vis[i]) {

                // First BFS: Find farthest node
                auto p = bfs(i, adj, vis);

                int farthest = p.first;

                // Second BFS: Find diameter
                vector<int> temp(n, 0);

                auto q = bfs(farthest, adj, temp);

                ans = max(ans, q.second);
            }
        }

        return ans;
    }
};
```

### Day 12: Shortest Cycle

**Problem:** Given an undirected, unweighted graph as an adjacency list, find the length of its shortest cycle. Return `-1` if the graph has no cycle.

**Approach:** BFS from every vertex.
1. For each start vertex `i`, run a BFS with a `dist` array and a `parent` array, both initialised to `-1`.
2. When a neighbour is unvisited, set its distance to `dist[node] + 1`, record its parent and push it.
3. When a neighbour is already visited and is not the parent of the current node, the BFS has found a non-tree edge, which closes a cycle. Its length is `dist[node] + dist[neighbor] + 1`.
4. Keep the minimum length over all start vertices.
5. If no cycle was found, return `-1`.

**Why the minimum over every start works:** From a single start vertex the formula can overestimate the length of a cycle it finds. When the start vertex lies on the shortest cycle, though, the formula gives the exact length. Trying every vertex as the start guarantees that the shortest cycle is found.

**Connection to Day 11:** Day 11 asked for the cheapest cycle in a weighted graph, solved by removing each edge and running Dijkstra. With no weights, plain BFS is enough.

**Where it is used:** Finding the shortest ring in a network (redundancy planning), computing a graph's girth in graph analysis, and spotting the tightest loop in a dependency or routing map.

**Complexity:** O(V · (V + E)) time (one BFS per vertex), O(V) space.

**Result:** 300 / 300 test cases passed (second attempt).

```cpp
class Solution {
public:
    int shortCycle(vector<vector<int>>& adj) {

        int V = adj.size();
        int ans = INT_MAX;

        for (int i = 0; i < V; i++) {

            vector<int> dist(V, -1);
            vector<int> parent(V, -1);

            queue<int> q;

            dist[i] = 0;
            q.push(i);

            while (!q.empty()) {

                int node = q.front();
                q.pop();

                for (auto neighbor : adj[node]) {

                    if (dist[neighbor] == -1) {

                        dist[neighbor] = dist[node] + 1;
                        parent[neighbor] = node;

                        q.push(neighbor);
                    }
                    else if (parent[node] != neighbor) {

                        int len = dist[node] + dist[neighbor] + 1;

                        ans = min(ans, len);
                    }
                }
            }
        }

        return (ans == INT_MAX) ? -1 : ans;
    }
};
```

### Day 11: Minimum Weight Cycle

**Problem:** Given a weighted undirected graph as an adjacency list, where each entry is `[neighbour, weight]`, find the total weight of the cycle with the smallest weight. Return `-1` if the graph has no cycle.

**Key idea:** Any cycle through an edge `(u, v)` is that edge plus a path from `u` back to `v` that does not use it. So the cheapest cycle through that edge is `w(u, v) + shortest path from u to v without that edge`, and the answer is the minimum of this value over all edges.

**Approach:** Remove each edge in turn and run Dijkstra.
1. Store every undirected edge once, only when `u < v`.
2. For each edge `(u, v, w)`, remove both directions from a working copy of the graph.
3. Run Dijkstra from `u` on the remaining graph.
4. If `v` is still reachable, the cycle cost is `dist[v] + w`. Update the global minimum.
5. Restore the removed edge before moving to the next one.
6. If no edge closes a cycle, return `-1`.

**Details that matter:** Distances use `long long` so the sums cannot overflow. The removed edge must be restored after every run, otherwise later edges would be tested on a damaged graph.

**Where it is used:** Finding the shortest ring in a network (redundancy and fault-tolerance analysis), computing a graph's girth, and spotting the tightest feedback loop in a routing or dependency map.

**Complexity:** O(E² log V) time (E Dijkstra runs, each O(E log V)), O(V + E) space for the graph copy and the distance array.

**Result:** 242 / 242 test cases passed on the first attempt.

```cpp
class Solution {
public:

    int findMinCycle(vector<vector<vector<int>>>& adj) {

        int V = adj.size();

        vector<vector<vector<int>>> graph = adj;

        vector<tuple<int, int, int>> edges;

        // Store every undirected edge only once
        for (int u = 0; u < V; u++) {
            for (auto edge : adj[u]) {

                int v = edge[0];
                int w = edge[1];

                if (u < v) {
                    edges.push_back({u, v, w});
                }
            }
        }

        long long ans = LLONG_MAX;

        // Try removing every edge
        for (auto [u, v, w] : edges) {

            // Remove edge u -> v
            auto it1 = find_if(graph[u].begin(), graph[u].end(),
                [&](const vector<int>& e) {
                    return e[0] == v && e[1] == w;
                });

            // Remove edge v -> u
            auto it2 = find_if(graph[v].begin(), graph[v].end(),
                [&](const vector<int>& e) {
                    return e[0] == u && e[1] == w;
                });

            if (it1 == graph[u].end() || it2 == graph[v].end())
                continue;

            vector<int> a = *it1;
            vector<int> b = *it2;

            graph[u].erase(it1);
            graph[v].erase(it2);

            // Dijkstra
            vector<long long> dist(V, LLONG_MAX);

            priority_queue<
                pair<long long, int>,
                vector<pair<long long, int>>,
                greater<pair<long long, int>>
            > pq;

            dist[u] = 0;
            pq.push({0, u});

            while (!pq.empty()) {

                auto [d, node] = pq.top();
                pq.pop();

                if (d > dist[node])
                    continue;

                for (auto edge : graph[node]) {

                    int next = edge[0];
                    int wt = edge[1];

                    if (dist[node] + wt < dist[next]) {

                        dist[next] = dist[node] + wt;

                        pq.push({dist[next], next});
                    }
                }
            }

            // Update minimum cycle
            if (dist[v] != LLONG_MAX) {
                ans = min(ans, dist[v] + w);
            }

            // Restore removed edge
            graph[u].push_back(a);
            graph[v].push_back(b);
        }

        return ans == LLONG_MAX ? -1 : (int)ans;
    }
};
```

### Day 10: Minimum Spanning Tree

**Problem:** Given a weighted undirected graph as an adjacency list, where each entry is `[neighbour, weight]`, find the total weight of a minimum spanning tree (MST): a set of edges that connects every vertex with the smallest possible total weight.

**Approach:** Prim's algorithm with a min-heap.
1. Create a min-heap of `{weight, node}` pairs and a `vis` array.
2. Push `{0, 0}` to start from node `0` at no cost.
3. Pop the cheapest entry. If its node is already in the tree, skip it.
4. Otherwise mark the node visited and add its weight to `sum`.
5. For every neighbour of the node that is not yet visited, push `{edgeWt, adjNode}`.
6. When the heap is empty, `sum` is the weight of the MST.

**Why greedy works:** Among all edges that connect the current tree to the rest of the graph, the cheapest one is always safe to add. This is the cut property, so the greedy choice never needs to be undone.

**Prim vs Dijkstra:** Both use a min-heap and look almost the same. Dijkstra stores the total distance from the source, while Prim stores only the weight of the single edge connecting a node to the tree.

**Where it is used:** Laying cable, pipelines or roads at minimum total cost, designing network topologies, and clustering (removing the heaviest MST edges splits data into groups).

**Complexity:** O(E log E) time (the same as O(E log V)), O(V + E) space.

**Result:** 237 / 237 test cases passed on the first attempt.

```cpp
class Solution {
public:
    int primMST(vector<vector<vector<int>>> &adj) {

        int V = adj.size();

        priority_queue<pair<int,int>,
                       vector<pair<int,int>>,
                       greater<pair<int,int>>> pq;

        vector<int> vis(V, 0);

        // {weight, node}
        pq.push({0, 0});

        int sum = 0;

        while(!pq.empty()) {

            int wt = pq.top().first;
            int node = pq.top().second;
            pq.pop();

            // Already visited
            if(vis[node] == 1) {
                continue;
            }

            vis[node] = 1;

            // Add edge weight to MST
            sum += wt;

            // Visit adjacent nodes
            for(auto it : adj[node]) {

                int adjNode = it[0];
                int edgeWt = it[1];

                if(!vis[adjNode]) {
                    pq.push({edgeWt, adjNode});
                }
            }
        }

        return sum;
    }
};
```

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
4. If the queue empties without reaching `v`, the graph has no path between them, so return `-1`.

**Why BFS:** All edges have equal weight, and BFS explores the graph level by level, so the first time it reaches `v` is guaranteed to be the shortest path.

**Complexity:** O(V + E) time, O(V) space.

```cpp
int minEdges(vector<vector<int>>& adj, int u, int v) {
    int n = adj.size();
    vector<int> dist(n, -1);
    queue<int> q;

    q.push(u);
    dist[u] = 0;

    while (!q.empty()) {
        int node = q.front();
        q.pop();

        if (node == v) return dist[node];

        for (int neighbour : adj[node]) {
            if (dist[neighbour] == -1) {
                dist[neighbour] = dist[node] + 1;
                q.push(neighbour);
            }
        }
    }
    return -1;
}
```

## Repository structure

```
21-days-dsa-streak/
├── README.md
├── day-01-minimum-edges-between-two-vertices.cpp
├── day-02-possible-paths-between-2-vertices.js
├── day-03-detect-cycle-in-an-undirected-graph.cpp
├── day-04-bipartite-graph.cpp
├── day-05-m-coloring-problem.cpp
├── day-06-detect-cycle-in-a-directed-graph.cpp
├── day-07-strongly-connected-components-kosaraju.cpp
├── day-08-ancestor-nodes-in-dag.cpp
├── day-09-shortest-path-with-at-most-k-nodes.cpp
├── day-10-minimum-spanning-tree.cpp
├── day-11-minimum-weight-cycle.cpp
├── day-12-shortest-cycle.cpp
├── day-13-diameter-of-a-graph.cpp
├── day-14-minimum-height-roots.cpp
├── day-15-length-of-longest-cycle-in-a-graph.cpp
├── day-16-kill-captain-america.cpp
├── day-17-level-of-nodes.cpp
├── day-18-euler-circuit-and-path.cpp
├── day-19-is-it-a-tree.cpp
├── day-20-shortest-path-in-weighted-undirected-graph.cpp
└── day-21-minimize-the-heights-ii.cpp
```

Each file starts with a short comment block:

```
// Problem   : <name>
// Platform  : GeeksforGeeks POTD
// Approach  : <2-3 lines>
// Time      : O(...)
// Space     : O(...)
```

## Running a solution locally

```bash
# C++ solutions
g++ -std=c++17 day-01-minimum-edges-between-two-vertices.cpp -o day01
./day01

# JavaScript solutions
node day-02-possible-paths-between-2-vertices.js
```

The solutions are written in the GeeksforGeeks function format (`class Solution`), so add your own driver code (`main()` in C++, a small test call in JavaScript) to run them locally.

## Challenge rules I followed

- Solve the GfG Problem of the Day, every day, for 21 consecutive days
- Post a screenshot of each solved problem on LinkedIn with #geekstreak and #npci, tagging GeeksforGeeks and NPCI
- Keep all screenshots for verification
- Post a final write-up on Day 21

## What I took from the 21 days

- The structure of the input decides the cost: general graph, tree, or one outgoing edge per node gave three very different complexities for the same kind of question.
- Old topics return inside new problems: BFS from Day 1 came back many times, Kosaraju from Day 7 powered Day 16, and Dijkstra from Day 11 returned on Day 20.
- Explaining why a solution works, in writing every day, mattered more than getting it accepted.
- Next: redo the problems that took more than one attempt, then Dynamic Programming and Heaps.

## Connect

- LinkedIn: [laksh-chinchmalatpure](https://linkedin.com/in/laksh-chinchmalatpure-999565328)
- GitHub: [LakshChinchmalatpure](https://github.com/LakshChinchmalatpure)
- Email: lakshchinchmalatpure@gmail.com

If this repo helps you, a star ⭐ is appreciated, and feel free to suggest a better approach in an issue.

---

*#geekstreak #npci #DSA #GeeksforGeeks #Cpp #JavaScript #ProblemSolving*
