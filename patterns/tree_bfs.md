<h1 align="center">Tree BFS (Level-Order Traversal)</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Pattern-Tree%20BFS-blueviolet?style=flat-square" />
  <img src="https://img.shields.io/badge/Category-Tree%2C%20BFS%2C%20Queue-blue?style=flat-square" />
</p>

## Overview

Level-order traversal uses a queue to process tree nodes one level at a time. The core idiom is `for _ in range(len(queue))` to isolate each level. Many tree problems are variations of this template.

**Problems using this pattern:**
- [Binary Tree Level Order Traversal](../Binary%20Tree%20Level%20Order%20Traversal.md)
- [Binary Tree Right Side View](../Binary%20Tree%20Right%20Side%20View.md)
- [Maximum Depth of Binary Tree](../Maximum%20Depth%20of%20Binary%20Tree.md) (BFS variant)
- [Invert Binary Tree](../Invert%20Binary%20Tree.md) (BFS variant)

---

## Shared Template

```python
from collections import deque

def level_order_traversal(root):
    """
    Template for BFS level-order traversal of a binary tree.
    Customize the per-node and per-level logic as needed.
    """
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        result.append(level)

    return result
```

---

## Variant: Right Side View (Last Node per Level)

```python
from collections import deque

def right_side_view(root):
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)
        for i in range(level_size):
            node = queue.popleft()
            if i == level_size - 1:
                result.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

    return result
```

## Variant: Level Count (Max Depth via BFS)

```python
from collections import deque

def max_depth_bfs(root):
    if not root:
        return 0

    queue = deque([root])
    depth = 0

    while queue:
        for _ in range(len(queue)):
            node = queue.popleft()
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        depth += 1

    return depth
```

## Variant: Per-Node Operation (Invert Tree via BFS)

```python
from collections import deque

def invert_tree_bfs(root):
    if not root:
        return None

    queue = deque([root])

    while queue:
        node = queue.popleft()
        node.left, node.right = node.right, node.left
        if node.left:
            queue.append(node.left)
        if node.right:
            queue.append(node.right)

    return root
```

---

## When to Use

| Scenario | Customization |
|----------|--------------|
| Collect values level by level | Append `node.val` to level list |
| Right/left side view | Track first or last node per level |
| Count levels (depth) | Increment counter per level |
| Modify tree level by level | Perform operation in the loop body |
| Zigzag traversal | Alternate append direction per level |

## Complexity

| Metric | Value |
|--------|-------|
| Time | O(n) — visit every node once |
| Space | O(n) — queue holds up to n/2 nodes at widest level |
