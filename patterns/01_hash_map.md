# Hash Map / Complement Pattern

## Recognize it
**Keywords:** pair, complement, target, exists, count pairs, two sum, difference equals k, “first/last seen”, subarray sum = k (with prefix sum).

**Structural trigger:** you can rewrite the condition as:
- `needed = target - current` (sum)
- `needed = current - k` / `needed = current + k` (difference / absolute difference)
- `needed_prefix = current_prefix - k` (subarray sum)

If brute force looks like nested loops and the inner loop is “search”, a hash map usually removes the inner loop.

## Mental model
Scan left → right. At each element, ask:
> “What would I need to have seen already for a solution to exist?”

Store what you’ve seen so far in `dict`/`set`.

## Standard templates (Python)

### A) Two Sum (return indices)
```python
def two_sum(nums, target):
    seen = {}  # value -> index
    for i, x in enumerate(nums):
        need = target - x
        if need in seen:
            return [seen[need], i]
        seen[x] = i
```

### B) Count pairs with sum = k
```python
from collections import defaultdict

def count_pairs_sum_k(nums, k):
    freq = defaultdict(int)
    ans = 0
    for x in nums:
        ans += freq[k - x]
        freq[x] += 1
    return ans
```

### C) Contains duplicate
```python
def contains_duplicate(nums):
    seen = set()
    for x in nums:
        if x in seen:
            return True
        seen.add(x)
    return False
```

## Examples

### Two Sum
Input: `nums=[2,7,11,15], target=9` → Output: `[0,1]`

### Count pairs
Input: `nums=[1,2,3,4,3], k=6`  
Pairs: (2,4), (3,3) → Output: `2`

## Complexity
Typically: **O(n)** time, **O(n)** space.

## Pitfalls
- Avoid using the same element twice (check before storing).
- For counting, duplicates are expected—use a frequency map.
- For “unique pairs”, you may need a set of normalized pairs or sort + two pointers.

## Common LeetCode examples
- 1 Two Sum
- 217 Contains Duplicate
- 560 Subarray Sum Equals K (prefix sum + hash map)
- 525 Contiguous Array (prefix sum variant)
