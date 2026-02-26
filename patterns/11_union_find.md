# Union-Find (Disjoint Set Union, DSU)

## Recognize it
**Keywords:** merge/connect, components, friend circles, provinces, dynamic connectivity, Kruskal MST.

Use DSU to efficiently union sets and test connectivity.

## Template (Python)
```python
class DSU:
    def __init__(self, n):
        self.p = list(range(n))
        self.r = [0]*n

    def find(self, x):
        while self.p[x] != x:
            self.p[x] = self.p[self.p[x]]
            x = self.p[x]
        return x

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False
        if self.r[ra] < self.r[rb]:
            ra, rb = rb, ra
        self.p[rb] = ra
        if self.r[ra] == self.r[rb]:
            self.r[ra] += 1
        return True
```

## Example
Number of Provinces (union connected cities).

## Complexity
Amortized ~**O(α(n))** per operation (almost constant).

## Pitfalls
- Always use path compression + union by rank/size.
- If nodes aren’t 0..n-1, map them to indices.
