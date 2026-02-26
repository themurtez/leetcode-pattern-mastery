# Heap / Priority Queue

## Recognize it
**Keywords:** top k, kth largest/smallest, merge k sorted lists, streaming median, schedule by earliest, “best next”.

If you repeatedly need the smallest/largest next item, use a heap.

## Templates (Python)
Python `heapq` is a min-heap.

### A) Top-k largest (min-heap of size k)
```python
import heapq

def top_k_largest(nums, k):
    h = []
    for x in nums:
        heapq.heappush(h, x)
        if len(h) > k:
            heapq.heappop(h)
    return h
```

### B) Kth largest (same idea)
```python
def kth_largest(nums, k):
    import heapq
    h = []
    for x in nums:
        heapq.heappush(h, x)
        if len(h) > k:
            heapq.heappop(h)
    return h[0]
```

## Example
Input: `nums=[3,2,1,5,6,4], k=2` → Output: `5`

## Complexity
Time **O(n log k)**, Space **O(k)**

## Pitfalls
- For max-heap behavior, push `-x`.
- For tuples, tie-breaking uses next tuple fields; add a unique id if needed.
