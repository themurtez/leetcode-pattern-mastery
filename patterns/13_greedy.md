# Greedy

## Recognize it
**Keywords:** minimize moves, maximize/minimize with local choice, scheduling, “pick earliest finish”, jump game, gas station.

Greedy works when a local choice can be proven globally optimal (exchange argument / invariant).

## Templates (Python)

### A) Jump Game (reachability)
```python
def can_jump(nums):
    far = 0
    for i, x in enumerate(nums):
        if i > far:
            return False
        far = max(far, i + x)
    return True
```

### B) Interval scheduling intuition
Sort by end time; take earliest finishing intervals to maximize count.

## Example
Jump Game:
Input: `[2,3,1,1,4]` → Output: `True`
Input: `[3,2,1,0,4]` → Output: `False`

## Complexity
Often **O(n)**.

## Pitfalls
- If you can’t justify the greedy choice, consider DP.
- Look for counterexamples.
