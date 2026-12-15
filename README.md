# 21-days-dsa-streak

> 21 days, 21 GeeksforGeeks Problem of the Day solutions in C++ and JavaScript with approach and complexity notes | #geekstreak × NPCI

![Language](https://img.shields.io/badge/language-C%2B%2B%20%7C%20JavaScript-blue)
![Challenge](https://img.shields.io/badge/challenge-21%20Day%20POTD-green)
![Platform](https://img.shields.io/badge/platform-GeeksforGeeks-2f8d46)
![Progress](https://img.shields.io/badge/progress-17%2F21-orange)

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
| 18 | | | | | | |
| 19 | | | | | | |
| 20 | | | | | | |
| 21 | | | | | | |

## Solution notes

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
6. If
