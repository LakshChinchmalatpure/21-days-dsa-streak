# 21-days-dsa-streak

> 21 days, 21 GeeksforGeeks Problem of the Day solutions in C++ with approach and complexity notes | #geekstreak × NPCI

![Language](https://img.shields.io/badge/language-C%2B%2B17-blue)
![Challenge](https://img.shields.io/badge/challenge-21%20Day%20POTD-green)
![Platform](https://img.shields.io/badge/platform-GeeksforGeeks-2f8d46)
![Progress](https://img.shields.io/badge/progress-1%2F21-orange)

## About

I'm taking part in the **21 Days POTD Challenge by GeeksforGeeks, powered by NPCI** (#geekstreak, #npci). The rule is simple: solve the GeeksforGeeks Problem of the Day every day for 21 consecutive days, with no gaps.

This repo is my public log of that streak. Each day gets one solution file, a short note on the approach, and its time and space complexity. The commit history shows the streak day by day.

**Why I'm doing it:** I'm a B.Tech IT student (SGGSIE&T Nanded) building toward AI/ML and full-stack engineering roles. Strong DSA fundamentals keep the systems I build (RAG pipelines, real-time apps) fast and correct, and daily practice is the most reliable way to build them.

## Progress

| Day | Date | Problem | Topic | Difficulty | Time | Space | Solution |
|:---:|:----:|---------|-------|:----------:|:----:|:-----:|:--------:|
| 1 | 29 Nov 2026 | Minimum Edges Between Two Vertices | Graphs, BFS | Easy | O(V + E) | O(V) | [day-01]([./day-01-minimum-edges-between-two-vertices.cpp](https://github.com/LakshChinchmalatpure/21-days-dsa-streak/blob/main/21-days-dsa-streak/day01/day01_code.txt)) |
| 2 | | | | | | | |
| 3 | | | | | | | |
| 4 | | | | | | | |
| 5 | | | | | | | |
| 6 | | | | | | | |
| 7 | | | | | | | |
| 8 | | | | | | | |
| 9 | | | | | | | |
| 10 | | | | | | | |
| 11 | | | | | | | |
| 12 | | | | | | | |
| 13 | | | | | | | |
| 14 | | | | | | | |
| 15 | | | | | | | |
| 16 | | | | | | | |
| 17 | | | | | | | |
| 18 | | | | | | | |
| 19 | | | | | | | |
| 20 | | | | | | | |
| 21 | | | | | | | |

## Featured solution: Day 1, Minimum Edges Between Two Vertices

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
├── day-02-<problem-name>.cpp
├── ...
└── day-21-<problem-name>.cpp
```

Each file starts with a short comment block:

```cpp
// Problem   : <name>
// Platform  : GeeksforGeeks POTD
// Approach  : <2-3 lines>
// Time      : O(...)
// Space     : O(...)
```

## Running a solution locally

```bash
g++ -std=c++17 day-01-minimum-edges-between-two-vertices.cpp -o day01
./day01
```

The solutions are written in the GeeksforGeeks function format (`class Solution`), so add your own `main()` to test locally.

## Challenge rules I'm following

- Solve the GfG Problem of the Day, every day, for 21 consecutive days
- Post a screenshot of each solved problem on LinkedIn with #geekstreak and #npci, tagging GeeksforGeeks and NPCI
- Keep all screenshots for verification
- Post a final write-up on Day 21

## Connect

- LinkedIn: [laksh-chinchmalatpure](https://linkedin.com/in/laksh-chinchmalatpure-999565328)
- GitHub: [LakshChinchmalatpure](https://github.com/LakshChinchmalatpure)
- Email: lakshchinchmalatpure@gmail.com

If this repo helps you, a star ⭐ is appreciated, and feel free to suggest a better approach in an issue.

---

*#geekstreak #npci #DSA #GeeksforGeeks #Cpp #ProblemSolving*
