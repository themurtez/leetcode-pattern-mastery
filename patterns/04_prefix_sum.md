# Prefix Sum

## Recognize it
**Keywords:** subarray sum equals k, cumulative sum, range sum, “between i and j”, negatives present.

Prefix sums turn range-sum queries into O(1) arithmetic.
With a hash map, they solve many subarray-sum problems in O(n).

## Core idea
Let `prefix[j] = sum(nums[0..j])`.
Then sum of subarray `i..j` is:
`prefix[j] - prefix[i-1]`

To make `i=0` work cleanly, pretend `prefix[-1] = 0`.

## Standard templates (Python)

### A) Count subarrays with sum = k
```python
from collections import defaultdict

def count_subarrays_sum_k(nums, k):
    freq = defaultdict(int)
    freq[0] = 1
    prefix = 0
    ans = 0
    for x in nums:
        prefix += x
        ans += freq[prefix - k]
        freq[prefix] += 1
    return ans
```

### B) Longest subarray with sum = k
```python
def longest_subarray_sum_k(nums, k):
    first = {0: -1}  # prefix -> earliest index (i-1)
    prefix = 0
    best = 0
    for j, x in enumerate(nums):
        prefix += x
        need = prefix - k
        if need in first:
            best = max(best, j - first[need])
        if prefix not in first:
            first[prefix] = j
    return best
```

## Example (longest)
Input: `nums=[1,-1,5,-2,3], k=3` → Output: `4` (subarray 0..3)

## Complexity
Time **O(n)**, Space **O(n)**

## Pitfalls
- Off-by-one: the map stores the index of `i-1` (hence `{0:-1}`).
- For “count”, store frequencies; for “longest”, store earliest index only.

## Common LeetCode examples
- 560 Subarray Sum Equals K
- 525 Contiguous Array
- 974 Subarray Sums Divisible by K
