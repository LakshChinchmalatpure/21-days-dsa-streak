# 21-days-dsa-streak

> 21 days, 21 GeeksforGeeks Problem of the Day solutions in C++ and JavaScript with approach and complexity notes | #geekstreak × NPCI

![Language](https://img.shields.io/badge/language-C%2B%2B%20%7C%20JavaScript-blue)
![Challenge](https://img.shields.io/badge/challenge-21%20Day%20POTD-green)
![Platform](https://img.shields.io/badge/platform-GeeksforGeeks-2f8d46)
![Progress](https://img.shields.io/badge/progress-4%2F21-orange)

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
| 5 | | | | | | |
| 6 | | | | | | |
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

        for (int i = 0; i
