# Backtracking (DFS over choices)

## Recognize it
**Keywords:** generate all, permutations, combinations, subsets, constraints, “choose k”, word search.

If you must explore many possibilities, do DFS + undo choices (backtrack).

## Template (subsets)
```python
def subsets(nums):
    res = []
    path = []
    def dfs(i):
        if i == len(nums):
            res.append(path[:])
            return
        dfs(i + 1)            # skip
        path.append(nums[i])  # take
        dfs(i + 1)
        path.pop()
    dfs(0)
    return res
```

## Template (permutations)
```python
def permute(nums):
    res = []
    used = [False]*len(nums)
    path = []
    def dfs():
        if len(path) == len(nums):
            res.append(path[:])
            return
        for i in range(len(nums)):
            if used[i]: 
                continue
            used[i] = True
            path.append(nums[i])
            dfs()
            path.pop()
            used[i] = False
    dfs()
    return res
```

## Example
Subsets:
Input: `[1,2]` → Output: `[[],[1],[2],[1,2]]` (order may vary)

## Complexity
Usually exponential.

## Pitfalls
- Always undo (`pop()` / `used[i]=False`).
- Duplicates require sort + skip logic.
