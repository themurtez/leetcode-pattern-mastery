# Two Pointers

## Recognize it
**Keywords:** sorted array, pair sum in sorted array, palindrome, remove duplicates, partition, “closest”, “merge”.

Two pointers is most natural when:
- The input is sorted (or can be sorted without breaking the requirement)
- You can move left/right inward based on comparisons

## Mental model
Maintain `l` and `r`. Use the ordering to decide which pointer to move to get closer to the goal.

## Standard templates (Python)

### A) Pair sum in sorted array
```python
def has_pair_sum_sorted(nums, target):
    l, r = 0, len(nums) - 1
    while l < r:
        s = nums[l] + nums[r]
        if s == target:
            return True
        if s < target:
            l += 1
        else:
            r -= 1
    return False
```

### B) Remove duplicates (in-place)
```python
def remove_duplicates(nums):
    if not nums:
        return 0
    w = 1
    for r in range(1, len(nums)):
        if nums[r] != nums[r-1]:
            nums[w] = nums[r]
            w += 1
    return w
```

### C) Palindrome check
```python
def is_palindrome(s):
    l, r = 0, len(s) - 1
    while l < r:
        if s[l] != s[r]:
            return False
        l += 1
        r -= 1
    return True
```

## Examples
- Two Sum II (sorted):
  - Input: `numbers=[2,7,11,15], target=9` → Output: `[1,2]` (1-indexed)

## Complexity
Usually: **O(n)** time, **O(1)** space.

## Pitfalls / Failure modes
- If you sort, you lose original indices (unless you keep pairs).
- For “unique triplets” (3Sum), you must skip duplicates carefully.
