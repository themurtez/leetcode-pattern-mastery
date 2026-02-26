# Sliding Window

## Recognize it
**Keywords:** longest/shortest substring/subarray, contiguous, “at most k”, “no repeating”, “minimum window”, “max consecutive”.

If it’s **contiguous** and you can expand/shrink while maintaining a condition, it’s sliding window.

## Mental model
Two pointers (`l`, `r`) define a window.
- Expand by moving `r`
- Fix violations by moving `l`
- Track the best window seen

## Standard templates (Python)

### A) Generic window (counts / constraints)
```python
def sliding_window(nums):
    l = 0
    for r, x in enumerate(nums):
        # add x to window
        while window_invalid():
            # remove nums[l] from window
            l += 1
        # update answer using [l..r]
```

### B) Longest substring without repeating characters
```python
def length_of_longest_substring(s):
    last = {}
    l = 0
    best = 0
    for r, ch in enumerate(s):
        if ch in last:
            l = max(l, last[ch] + 1)
        last[ch] = r
        best = max(best, r - l + 1)
    return best
```

## Examples
- Input: `s="abcabcbb"` → Output: `3` ( "abc" )

## Complexity
Typically: **O(n)** time; space depends on tracking structure (**O(k)**).

## When it fails (important)
Sliding window relies on **monotonicity** of the constraint when moving pointers.
- Works great for “at most K distinct”, “no repeats”, etc.
- For sum constraints with **negative numbers**, window sum isn’t monotonic → use **prefix sum**.

## Common LeetCode examples
- 3 Longest Substring Without Repeating Characters
- 76 Minimum Window Substring
- 424 Longest Repeating Character Replacement
