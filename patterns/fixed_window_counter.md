<h1 align="center">Fixed-Size Window with Frequency Counter</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Pattern-Fixed%20Window%20Counter-blueviolet?style=flat-square" />
  <img src="https://img.shields.io/badge/Category-Sliding%20Window%2C%20HashMap%2C%20String-blue?style=flat-square" />
</p>

## Overview

When checking if a substring/subarray of a **fixed size** satisfies a frequency-based condition, use a fixed-size sliding window with a `Counter` or frequency map. Slide the window one position at a time, adding the new element and removing the element that falls out.

**Problems using this pattern:**
- [Permutation in String](../Permutation%20in%20String.md)
- [Find All Anagrams in a String](../Find%20All%20Anagrams%20in%20a%20String.MD)
- [Maximum Average Subarray I](../Maximum%20Average%20Subarray%20I.md)
- [Maximum Points You Can Obtain from Cards](../Maximum%20Points%20You%20Can%20Obtain%20from%20Cards.md)

---

## Shared Template

```python
from collections import Counter

def fixed_window_match(s, target):
    """
    Find positions in `s` where a window of len(target) has
    the same character frequency as `target`.
    """
    k = len(target)
    if k > len(s):
        return []

    target_count = Counter(target)
    window = Counter()
    results = []

    for i in range(len(s)):
        # Add new character to window
        window[s[i]] += 1

        # Remove character that falls out of window
        if i >= k:
            leaving = s[i - k]
            window[leaving] -= 1
            if window[leaving] == 0:
                del window[leaving]

        # Check if window matches target frequency
        if window == target_count:
            results.append(i - k + 1)

    return results
```

---

## Variant: Check Existence (Permutation in String)

```python
from collections import Counter

def check_inclusion(s1, s2):
    k = len(s1)
    if k > len(s2):
        return False

    target = Counter(s1)
    window = Counter()

    for i in range(len(s2)):
        window[s2[i]] += 1

        if i >= k:
            window[s2[i - k]] -= 1
            if window[s2[i - k]] == 0:
                del window[s2[i - k]]

        if window == target:
            return True

    return False
```

## Variant: Fixed-Size Sum Window (Maximum Average)

```python
def max_average(nums, k):
    curr_sum = sum(nums[:k])
    max_sum = curr_sum

    for i in range(k, len(nums)):
        curr_sum += nums[i] - nums[i - k]
        max_sum = max(max_sum, curr_sum)

    return max_sum / k
```

---

## When to Use

| Signal | This Pattern Applies |
|--------|---------------------|
| "Substring of length K with property X" | Yes |
| "Anagram / permutation exists in string" | Yes |
| "Maximum/minimum of fixed-size subarray" | Yes |
| Frequency comparison between target and window | Yes |

## Complexity

| Metric | Value |
|--------|-------|
| Time | O(n) — single pass with O(1) per-step counter ops |
| Space | O(1) — bounded by alphabet size (26 for lowercase) |
