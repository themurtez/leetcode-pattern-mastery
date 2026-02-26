# Bit Manipulation

## Recognize it
**Keywords:** XOR, parity, single number, bitmask, subset masks, power of two, hamming distance.

## Common snippets (Python)

### Power of two
```python
def is_power_of_two(x):
    return x > 0 and (x & (x - 1)) == 0
```

### Lowest set bit
```python
lowbit = x & -x
```

### XOR cancels pairs
```python
def single_number(nums):
    x = 0
    for v in nums:
        x ^= v
    return x
```

## Example
Single Number:
Input: `[4,1,2,1,2]` → Output: `4`

## Complexity
Bit ops are **O(1)** per operation.

## Pitfalls
- Shifts with negatives can be tricky conceptually.
- Python ints are unbounded, but bit ops behave consistently.
