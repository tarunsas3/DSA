<h1 align="center">Sliding Window (Variable Size)</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Pattern-Sliding%20Window-blueviolet?style=flat-square" />
  <img src="https://img.shields.io/badge/Category-Two%20Pointers%2C%20String%2C%20Array-blue?style=flat-square" />
</p>

## Overview

The variable-size sliding window pattern maintains a window `[left, right]` that expands by moving `right` and shrinks by moving `left` when a constraint is violated. Track the maximum (or minimum) valid window size.

**Problems using this pattern:**
- [Longest Substring Without Repeating Characters](../Longest%20Substring%20Without%20Repeating%20Characters.md)
- [Longest Repeating Character Replacement](../Longest%20Repeating%20Character%20Replacement.md)
- [Longest Substring with At Most K Distinct Characters](../Longest%20Substring%20with%20At%20Most%20K%20Distinct%20Characters.md)
- [Max Consecutive Ones III](../Max%20Consecutive%20Ones%20III.md)
- [Maximum Erasure Value](../Maximum%20Erasure%20Value.md)

---

## Shared Template

```python
def sliding_window(data):
    left = 0
    max_len = 0
    # window state (set, dict, counter, etc.)
    state = ...

    for right in range(len(data)):
        # 1. Expand: add data[right] to window state
        expand(state, data[right])

        # 2. Shrink: while window is invalid, remove from left
        while not is_valid(state):
            shrink(state, data[left])
            left += 1

        # 3. Update answer
        max_len = max(max_len, right - left + 1)

    return max_len
```

---

## Variant: Longest Substring Without Repeating Characters

```python
def length_of_longest_substring(s):
    char_set = set()
    left = 0
    max_len = 0

    for right in range(len(s)):
        while s[right] in char_set:
            char_set.remove(s[left])
            left += 1
        char_set.add(s[right])
        max_len = max(max_len, right - left + 1)

    return max_len
```

## Variant: At Most K Distinct Characters

```python
from collections import defaultdict

def longest_k_distinct(s, k):
    char_count = defaultdict(int)
    left = 0
    max_len = 0

    for right in range(len(s)):
        char_count[s[right]] += 1

        while len(char_count) > k:
            char_count[s[left]] -= 1
            if char_count[s[left]] == 0:
                del char_count[s[left]]
            left += 1

        max_len = max(max_len, right - left + 1)

    return max_len
```

## Variant: At Most K Replacements (Max Frequency)

```python
def character_replacement(s, k):
    count = [0] * 26
    left = 0
    max_len = 0
    max_count = 0

    for right in range(len(s)):
        count[ord(s[right]) - ord('A')] += 1
        max_count = max(max_count, count[ord(s[right]) - ord('A')])

        while (right - left + 1) - max_count > k:
            count[ord(s[left]) - ord('A')] -= 1
            left += 1

        max_len = max(max_len, right - left + 1)

    return max_len
```

---

## When to Use

| Signal | This Pattern Applies |
|--------|---------------------|
| "Longest subarray/substring with condition X" | Yes |
| "At most K" violations allowed | Yes |
| Contiguous sequence optimization | Yes |
| Need to track frequency/count in window | Yes |

## Complexity

| Metric | Value |
|--------|-------|
| Time | O(n) — each element enters/exits the window at most once |
| Space | O(k) — where k is the state size (character set, freq map) |
