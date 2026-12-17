# 21-days-dsa-streak

> 21 days, 21 GeeksforGeeks Problem of the Day solutions in C++ and JavaScript with approach and complexity notes | #geekstreak × NPCI

![Language](https://img.shields.io/badge/language-C%2B%2B%20%7C%20JavaScript-blue)
![Challenge](https://img.shields.io/badge/challenge-21%20Day%20POTD-green)
![Platform](https://img.shields.io/badge/platform-GeeksforGeeks-2f8d46)
![Progress](https://img.shields.io/badge/progress-19%2F21-orange)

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
| 19 | 17 Dec 2026 | Is it a Tree | Graphs, BFS, Trees | Medium | O(V + E) | O(V + E) |
| 20 | | | | | | |
| 21 | | | | | | |

## Solution notes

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

**Key idea:** Euler's theorem. There is no need to search for the walk.
