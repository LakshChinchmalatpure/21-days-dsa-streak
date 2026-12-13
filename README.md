# 21-days-dsa-streak

> 21 days, 21 GeeksforGeeks Problem of the Day solutions in C++ and JavaScript with approach and complexity notes | #geekstreak × NPCI

![Language](https://img.shields.io/badge/language-C%2B%2B%20%7C%20JavaScript-blue)
![Challenge](https://img.shields.io/badge/challenge-21%20Day%20POTD-green)
![Platform](https://img.shields.io/badge/platform-GeeksforGeeks-2f8d46)
![Progress](https://img.shields.io/badge/progress-15%2F21-orange)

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
| 16 | | | | | | |
| 17 | | | | | | |
| 18 | | | | | | |
| 19 | | | | | | |
| 20 | | | | | | |
| 21 | | | | | | |

## Solution notes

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

**Where it is used:** Detecting loops in
