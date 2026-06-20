<h1 align="center">Tree DFS with Height Computation</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Pattern-Tree%20DFS%20Height-blueviolet?style=flat-square" />
  <img src="https://img.shields.io/badge/Category-Tree%2C%20DFS%2C%20Recursion-blue?style=flat-square" />
</p>

## Overview

Many tree problems compute properties based on subtree heights using post-order DFS. The core pattern: recurse on left and right children, combine their heights, optionally update a global result, and return the height to the parent.

**Problems using this pattern:**
- [Maximum Depth of Binary Tree](../Maximum%20Depth%20of%20Binary%20Tree.md)
- [Diameter of Binary Tree](../Diameter%20of%20Binary%20Tree.md)
- [Balanced Binary Tree](../Balanced%20Binary%20Tree.md)
- [Count Good Nodes in Binary Tree](../Count%20Good%20Nodes%20in%20Binary%20Tree.md)

---

## Shared Template

```python
def tree_height_dfs(root):
    """
    Template for computing tree properties via post-order DFS.
    Returns height; can update external state for diameter, balance, etc.
    """
    result = [0]  # mutable container for global state

    def dfs(node):
        if not node:
            return 0

        left = dfs(node.left)
        right = dfs(node.right)

        # Update global property (customize per problem)
        result[0] = max(result[0], left + right)

        # Return height to parent
        return 1 + max(left, right)

    dfs(root)
    return result[0]
```

---

## Variant: Maximum Depth

```python
def max_depth(root):
    if not root:
        return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))
```

## Variant: Diameter (Max Path Length)

```python
def diameter(root):
    max_diameter = [0]

    def dfs(node):
        if not node:
            return 0
        left = dfs(node.left)
        right = dfs(node.right)
        max_diameter[0] = max(max_diameter[0], left + right)
        return 1 + max(left, right)

    dfs(root)
    return max_diameter[0]
```

## Variant: Balanced Check (Early Termination with -1)

```python
def is_balanced(root):
    def dfs(node):
        if not node:
            return 0

        left = dfs(node.left)
        if left == -1:
            return -1

        right = dfs(node.right)
        if right == -1:
            return -1

        if abs(left - right) > 1:
            return -1

        return 1 + max(left, right)

    return dfs(root) != -1
```

---

## When to Use

| Scenario | Customization |
|----------|--------------|
| Compute tree height/depth | Return `1 + max(left, right)` |
| Compute diameter | Track `left + right` globally |
| Check balanced property | Return -1 as early termination signal |
| Max path sum | Track `node.val + left + right` globally |
| Count nodes with property | Pass accumulator or use global state |

## Complexity

| Metric | Value |
|--------|-------|
| Time | O(n) — visit every node once |
| Space | O(h) — recursion stack depth (h = tree height) |
