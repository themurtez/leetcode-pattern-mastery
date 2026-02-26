# Stack (Matching + Monotonic Stack)

## Recognize it
**Keywords:** valid parentheses, next greater, nearest smaller, daily temperatures, histogram, stock span.

If you need to “look back” and pop previous items until a condition holds, use a stack.

## Matching stack template (parentheses)
```python
def is_valid(s):
    st = []
    mp = {')':'(', ']':'[', '}':'{'}
    for ch in s:
        if ch in mp:
            if not st or st.pop() != mp[ch]:
                return False
        else:
            st.append(ch)
    return not st
```

## Monotonic stack template (next greater index)
```python
def next_greater_indices(nums):
    st = []  # indices, values decreasing
    res = [-1] * len(nums)
    for i, x in enumerate(nums):
        while st and nums[st[-1]] < x:
            res[st.pop()] = i
        st.append(i)
    return res
```

## Example
Daily Temperatures:
Input: `[73,74,75,71,69,72,76,73]`
Output: `[1,1,4,2,1,1,0,0]`

## Complexity
Time **O(n)**, Space **O(n)**

## Pitfalls
- Use indices when you need distances.
- Choose monotonic direction based on “next greater” vs “next smaller”.
