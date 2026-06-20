<h1 align="center">Grid Traversal (BFS / DFS)</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Pattern-Grid%20Traversal-blueviolet?style=flat-square" />
  <img src="https://img.shields.io/badge/Category-Graph%2C%20DFS%2C%20BFS%2C%20Matrix-blue?style=flat-square" />
</p>

## Overview

Many grid/matrix problems share a common traversal framework: iterate over cells, launch BFS or DFS on unvisited land/target cells, and use 4-directional movement with boundary checks.

**Problems using this pattern:**
- [Number of Islands](../Number%20of%20Islands.md)
- [Max Area of Island](../Max%20Area%20of%20Island.md)
- [Pacific Atlantic Water Flow](../Pacific%20Atlantic%20Water%20Flow.md)
- [Surrounded Regions](../Surrounded%20Regions.md)

---

## Shared Utilities

### Grid Setup

```python
rows, cols = len(grid), len(grid[0])
```

### 4-Directional Movement

```python
DIRECTIONS = [(-1, 0), (1, 0), (0, -1), (0, 1)]
```

### Boundary Check

```python
def in_bounds(r, c, rows, cols):
    return 0 <= r < rows and 0 <= c < cols
```

---

## Template: BFS on Grid

```python
from collections import deque

def bfs(grid, start_r, start_c, rows, cols):
    queue = deque([(start_r, start_c)])
    grid[start_r][start_c] = "0"  # mark visited

    while queue:
        r, c = queue.popleft()
        for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == "1":
                queue.append((nr, nc))
                grid[nr][nc] = "0"
```

## Template: DFS on Grid (Recursive)

```python
def dfs(grid, r, c, rows, cols):
    if r < 0 or r >= rows or c < 0 or c >= cols or grid[r][c] == 0:
        return 0
    grid[r][c] = 0  # mark visited
    area = 1
    for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
        area += dfs(grid, r + dr, c + dc, rows, cols)
    return area
```

## Template: DFS with Visited Set

```python
def dfs(grid, r, c, rows, cols, visited, prev_height):
    if (
        r < 0 or r >= rows or
        c < 0 or c >= cols or
        (r, c) in visited or
        grid[r][c] < prev_height
    ):
        return
    visited.add((r, c))
    for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
        dfs(grid, r + dr, c + dc, rows, cols, visited, grid[r][c])
```

---

## When to Use

| Scenario | Approach |
|----------|----------|
| Count connected components | BFS/DFS, mark visited |
| Compute area of component | DFS returning count |
| Reachability from borders | DFS/BFS starting from edges |
| Flood fill / marking | DFS with in-place mutation |

## Complexity

| Metric | Value |
|--------|-------|
| Time | O(m * n) |
| Space | O(m * n) worst case (queue/recursion stack) |
