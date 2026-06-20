<h1 align="center">Topological Sort (Cycle Detection & Ordering)</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Pattern-Topological%20Sort-blueviolet?style=flat-square" />
  <img src="https://img.shields.io/badge/Category-Graph%2C%20DFS%2C%20BFS%2C%20DAG-blue?style=flat-square" />
</p>

## Overview

Topological sort orders nodes in a directed graph such that for every edge `u -> v`, `u` comes before `v`. It's used for dependency resolution and cycle detection. Two common implementations: DFS with state tracking (cycle detection) and BFS with indegree (Kahn's algorithm).

**Problems using this pattern:**
- [Course Schedule](../Course%20Schedule.md)
- [Course Schedule II](../Course%20Schedule%20II.md)

---

## Shared Utilities

### Build Adjacency List

```python
from collections import defaultdict

def build_graph(num_nodes, edges):
    """Build adjacency list from edge list."""
    adj = defaultdict(list)
    for src, dst in edges:
        adj[src].append(dst)
    return adj
```

---

## Template: DFS Cycle Detection

```python
def has_cycle(num_nodes, edges):
    """
    Returns True if the directed graph has a cycle.
    Uses 3-state DFS: 0=unvisited, 1=visiting, 2=visited.
    """
    adj = {i: [] for i in range(num_nodes)}
    for src, dst in edges:
        adj[src].append(dst)

    visited = [0] * num_nodes  # 0=unvisited, 1=visiting, 2=visited

    def dfs(node):
        if visited[node] == 1:
            return True   # cycle detected
        if visited[node] == 2:
            return False  # already fully processed

        visited[node] = 1
        for neighbor in adj[node]:
            if dfs(neighbor):
                return True
        visited[node] = 2
        return False

    for node in range(num_nodes):
        if dfs(node):
            return True

    return False
```

## Template: Kahn's Algorithm (BFS Topological Order)

```python
from collections import defaultdict, deque

def topological_order(num_nodes, edges):
    """
    Returns topological ordering of nodes, or [] if a cycle exists.
    Uses Kahn's algorithm (indegree-based BFS).
    """
    adj = defaultdict(list)
    indegree = [0] * num_nodes

    for src, dst in edges:
        adj[src].append(dst)
        indegree[dst] += 1

    queue = deque([i for i in range(num_nodes) if indegree[i] == 0])
    result = []

    while queue:
        node = queue.popleft()
        result.append(node)
        for neighbor in adj[node]:
            indegree[neighbor] -= 1
            if indegree[neighbor] == 0:
                queue.append(neighbor)

    return result if len(result) == num_nodes else []
```

---

## When to Use

| Scenario | Approach |
|----------|----------|
| "Can all tasks be completed?" | DFS cycle detection |
| "Return valid ordering" | Kahn's algorithm (BFS) |
| Dependency resolution | Topological sort |
| Detect deadlocks/circular deps | Cycle detection |

## Complexity

| Metric | Value |
|--------|-------|
| Time | O(N + E) — N nodes, E edges |
| Space | O(N + E) — adjacency list + visited/indegree arrays |
