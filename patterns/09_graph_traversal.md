# Graph Traversal (BFS / DFS)

## Recognize it
**Keywords:** graph, grid, islands, components, “can reach”, shortest path (unweighted), levels.

## Mental model
- **DFS**: explore a component fully (connectivity)
- **BFS**: shortest path in an unweighted graph (levels)

## Templates (Python)

### DFS (iterative, avoids recursion depth issues)
```python
def dfs(start, neighbors):
    stack = [start]
    seen = {start}
    while stack:
        node = stack.pop()
        for nxt in neighbors(node):
            if nxt in seen:
                continue
            seen.add(nxt)
            stack.append(nxt)
    return seen
```

### BFS shortest path (unweighted)
```python
from collections import deque

def bfs_shortest(start, neighbors):
    q = deque([(start, 0)])
    seen = {start}
    while q:
        node, dist = q.popleft()
        # if node is goal: return dist
        for nxt in neighbors(node):
            if nxt in seen:
                continue
            seen.add(nxt)
            q.append((nxt, dist + 1))
```

## Example
Number of Islands (grid DFS/BFS) is a connected-components problem.

## Complexity
Time **O(V+E)**, Space **O(V)**

## Pitfalls
- Mark visited when enqueuing to avoid duplicates.
- For weighted edges, BFS isn’t enough → Dijkstra.
