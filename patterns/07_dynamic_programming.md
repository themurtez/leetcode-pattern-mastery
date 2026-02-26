# Dynamic Programming (DP)

## Recognize it
**Keywords:** optimal, max/min, number of ways, decision at each step, overlapping subproblems, “take/skip”.

If brute force branches and recomputes the same subproblem, DP is likely.

## DP recipe
1) Define the state in words (what does dp[i] mean?)
2) Write a recurrence (transition)
3) Set base cases
4) Decide iteration order
5) Optimize space if possible

## Templates (Python)

### A) 1D take/skip (House Robber)
```python
def rob(nums):
    prev2 = 0
    prev1 = 0
    for x in nums:
        cur = max(prev1, prev2 + x)
        prev2, prev1 = prev1, cur
    return prev1
```

### B) Grid DP (unique paths)
```python
def unique_paths(m, n):
    dp = [1] * n
    for _ in range(1, m):
        for j in range(1, n):
            dp[j] += dp[j-1]
    return dp[-1]
```

## Example
House Robber:
Input: `[2,7,9,3,1]` → Output: `12`

## Complexity
Depends on state size and transitions (often **O(n)** or **O(m*n)**).

## Pitfalls
- Bad state definition → everything breaks. Write state clearly first.
- Missing base cases (empty, length 1).
