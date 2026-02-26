# Binary Search (Array + Binary Search on Answer)

## Recognize it
**Keywords:** sorted, rotated, first/last occurrence, boundary, “minimum feasible”, “maximize minimum”, capacity, threshold.

Two types:
1) Classic: find an item/boundary in a sorted structure
2) On answer: find smallest/largest value that satisfies a monotonic predicate `can(x)`

## Classic templates (Python)

### A) Standard binary search
```python
def binary_search(nums, target):
    l, r = 0, len(nums) - 1
    while l <= r:
        m = (l + r) // 2
        if nums[m] == target:
            return m
        if nums[m] < target:
            l = m + 1
        else:
            r = m - 1
    return -1
```

### B) First true boundary (lower bound style)
```python
def first_true(can, lo, hi):
    # returns smallest x in [lo, hi] such that can(x) is True
    while lo < hi:
        mid = (lo + hi) // 2
        if can(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo
```

## Binary search on answer
### Mental model
You’re not searching an array; you’re searching a range of possible answers.
Define `can(x)` that’s monotonic (False…False, True…True).

### Example problems
- Koko Eating Bananas (min speed)
- Ship Within Days (min capacity)

## Complexity
Classic: **O(log n)**  
On answer: **O(log R * cost(can))**

## Pitfalls
- Wrong bounds cause missed answers.
- Predicate must be monotonic (if not, binary search on answer doesn’t apply).
