# Intervals (Sort + Sweep)

## Recognize it
**Keywords:** merge intervals, overlap, meeting rooms, insert interval, schedule, free time.

If you see `[start, end]` ranges, sort by start and sweep.

## Templates (Python)

### A) Merge intervals
```python
def merge(intervals):
    intervals.sort(key=lambda x: x[0])
    out = []
    for s, e in intervals:
        if not out or out[-1][1] < s:
            out.append([s, e])
        else:
            out[-1][1] = max(out[-1][1], e)
    return out
```

### B) Can attend all meetings (no overlaps)
```python
def can_attend(intervals):
    intervals.sort(key=lambda x: x[0])
    for i in range(1, len(intervals)):
        if intervals[i][0] < intervals[i-1][1]:
            return False
    return True
```

## Example
Merge:
Input: `[[1,3],[2,6],[8,10],[15,18]]` → Output: `[[1,6],[8,10],[15,18]]`

## Complexity
Time **O(n log n)**, Space **O(n)**

## Pitfalls
- Inclusive vs exclusive endpoints.
- Sorting key must match semantics.
