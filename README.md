# 21-days-dsa-streak

> 21 days, 21 GeeksforGeeks Problem of the Day solutions in C++ and JavaScript with approach and complexity notes | #geekstreak × NPCI

![Language](https://img.shields.io/badge/language-C%2B%2B%20%7C%20JavaScript-blue)
![Challenge](https://img.shields.io/badge/challenge-21%20Day%20POTD-green)
![Platform](https://img.shields.io/badge/platform-GeeksforGeeks-2f8d46)
![Progress](https://img.shields.io/badge/progress-12%2F21-orange)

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

**Connection
