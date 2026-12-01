# ADSAA Lab Manual

**Advanced Data Structures & Algorithm Analysis – Lab Experiments (Aim → Algorithm → Program → Result)**

> **Language:** Python 3 (shortest way to express each algorithm). Run any program with `python3 file.py`. No external libraries are needed.
> Timing values in Experiments 5 and 6 vary by machine; the trends are what matter.

## Index

| # | Experiment |
|---|-----------|
| 1 | AVL Tree (file input, insert, delete, inorder to file) |
| 2 | Min Heap & Max Heap using arrays |
| 3 | BFT & DFT (Adjacency Matrix and Adjacency List) |
| 4 | Bi-connected Components |
| 5 | Quick Sort vs Merge Sort timing |
| 6 | Single Source Shortest Path: Matrix vs List |
| 7 | Job Sequencing with Deadlines (Greedy) |
| 8 | Fractional Knapsack (Greedy) |
| 9 | 0/1 Knapsack (Dynamic Programming) |
| 10 | N-Queens (Backtracking) |
| 11 | 0/1 Knapsack (Backtracking) |
| 12 | Travelling Salesperson (Branch and Bound) |

---

## Experiment 1: AVL Tree

**Aim:** Construct an AVL tree from elements stored in a file, implement insert and delete, and write the inorder contents to a new file.

**Algorithm**
1. Read the numbers from `input.txt` and insert each one using BST insertion.
2. After every insert or delete, update heights and compute the balance factor `bf = h(left) - h(right)`.
3. If `bf > 1` (left heavy) use LL (right rotation) or LR (left rotation on the child, then right rotation).
4. If `bf < -1` (right heavy) use RR (left rotation) or RL (right rotation on the child, then left rotation).
5. Delete: remove as in a BST (replace a two-child node with its inorder successor), then rebalance on the way back up.
6. Write the inorder traversal to `output.txt`.

**Complexity:** insert and delete are O(log n).

**Program**

```python
class N:
    def __init__(s, k): s.k = k; s.l = s.r = None; s.h = 1

h = lambda n: n.h if n else 0
def upd(n): n.h = 1 + max(h(n.l), h(n.r))
def bal(n): return h(n.l) - h(n.r)
def rotR(y): x = y.l; y.l = x.r; x.r = y; upd(y); upd(x); return x
def rotL(x): y = x.r; x.r = y.l; y.l = x; upd(x); upd(y); return y

def fix(n):
    upd(n); b = bal(n)
    if b > 1:
        if bal(n.l) < 0: n.l = rotL(n.l)      # LR case
        return rotR(n)                        # LL case
    if b < -1:
        if bal(n.r) > 0: n.r = rotR(n.r)      # RL case
        return rotL(n)                        # RR case
    return n

def insert(n, k):
    if not n: return N(k)
    if k < n.k: n.l = insert(n.l, k)
    elif k > n.k: n.r = insert(n.r, k)
    return fix(n)

def delete(n, k):
    if not n: return n
    if k < n.k: n.l = delete(n.l, k)
    elif k > n.k: n.r = delete(n.r, k)
    else:
        if not n.l or not n.r: return n.l or n.r
        s = n.r
        while s.l: s = s.l                    # inorder successor
        n.k = s.k; n.r = delete(n.r, s.k)
    return fix(n)

def inorder(n): return inorder(n.l) + [n.k] + inorder(n.r) if n else []

open("input.txt", "w").write("10 20 30 40 50 25")          # sample input file
root = None
for x in map(int, open("input.txt").read().split()): root = insert(root, x)
print("Constructed tree inorder:", inorder(root), "| root =", root.k)
root = insert(root, 5);  print("After insert 5 :", inorder(root))
root = delete(root, 40); print("After delete 40:", inorder(root), "| root =", root.k)
open("output.txt", "w").write(" ".join(map(str, inorder(root))))
print("output.txt contains:", open("output.txt").read())
```

**Output**

```
Constructed tree inorder: [10, 20, 25, 30, 40, 50] | root = 30
After insert 5 : [5, 10, 20, 25, 30, 40, 50]
After delete 40: [5, 10, 20, 25, 30, 50] | root = 20
output.txt contains: 5 10 20 25 30 50
```

**Result:** The AVL tree stayed balanced after every operation, and the inorder (sorted) output was written to `output.txt`.

---

## Experiment 2: Min Heap and Max Heap

**Aim:** Construct a Min Heap and a Max Heap using arrays, delete any element, and display the heap.

**Algorithm**
1. Array layout: parent of `i` is `(i-1)//2`, children are `2i+1` and `2i+2`.
2. Insert: append at the end, then sift up while the heap property is violated.
3. Delete element `x`: find its index `i`, replace it with the last element, shrink the array, then sift up and sift down from `i`.
4. A single class works for both heaps by passing a comparison function (`<` for min, `>` for max).

**Complexity:** insert and delete are O(log n); finding the element is O(n).

**Program**

```python
class Heap:
    def __init__(s, cmp): s.a = []; s.c = cmp      # cmp(x,y): True if x belongs above y
    def up(s, i):
        while i and s.c(s.a[i], s.a[(i-1)//2]):
            p = (i-1)//2; s.a[i], s.a[p] = s.a[p], s.a[i]; i = p
    def down(s, i):
        n = len(s.a)
        while True:
            t = i
            for c in (2*i+1, 2*i+2):
                if c < n and s.c(s.a[c], s.a[t]): t = c
            if t == i: return
            s.a[i], s.a[t] = s.a[t], s.a[i]; i = t
    def insert(s, x): s.a.append(x); s.up(len(s.a)-1)
    def delete(s, x):
        i = s.a.index(x); s.a[i] = s.a[-1]; s.a.pop()
        if i < len(s.a): s.up(i); s.down(i)

data = [40, 10, 30, 50, 20, 60]
for name, c in (("Min", lambda x, y: x < y), ("Max", lambda x, y: x > y)):
    hp = Heap(c)
    for x in data: hp.insert(x)
    print(f"{name} heap          :", hp.a)
    hp.delete(30)
    print(f"{name} heap (del 30) :", hp.a)
```

**Output**

```
Min heap          : [10, 20, 30, 50, 40, 60]
Min heap (del 30) : [10, 20, 60, 50, 40]
Max heap          : [60, 40, 50, 10, 20, 30]
Max heap (del 30) : [60, 40, 50, 10, 20]
```

**Result:** Both heaps were built using arrays, and the heap property was preserved after deleting an arbitrary element.

---

## Experiment 3: BFT and DFT

**Aim:** Implement Breadth First Traversal and Depth First Traversal of a graph represented by (a) an adjacency matrix and (b) adjacency lists.

**Algorithm**
- **BFT:** put the start vertex in a queue and mark it. Repeatedly dequeue a vertex, visit it, and enqueue all unvisited neighbours.
- **DFT:** visit the vertex, mark it, and recursively visit each unvisited neighbour.
- The only difference between the two representations is how neighbours are fetched: matrix row scan, or list lookup.

**Complexity:** O(V²) with a matrix, O(V+E) with lists.

**Program**

```python
from collections import deque

n = 5; edges = [(0,1), (0,2), (1,3), (2,3), (3,4)]
M = [[0]*n for _ in range(n)]; L = [[] for _ in range(n)]
for u, v in edges:
    M[u][v] = M[v][u] = 1; L[u].append(v); L[v].append(u)

nbr_matrix = lambda u: [v for v in range(n) if M[u][v]]   # a) adjacency matrix
nbr_list   = lambda u: L[u]                                # b) adjacency list

def bft(s, nbr):
    seen = {s}; q = deque([s]); out = []
    while q:
        u = q.popleft(); out.append(u)
        for v in nbr(u):
            if v not in seen: seen.add(v); q.append(v)
    return out

def dft(u, nbr, seen=None, out=None):
    seen = set() if seen is None else seen; out = [] if out is None else out
    seen.add(u); out.append(u)
    for v in nbr(u):
        if v not in seen: dft(v, nbr, seen, out)
    return out

print("Adjacency matrix:"); [print("  ", r) for r in M]
print("Adjacency list  :", L)
print("BFT (matrix):", bft(0, nbr_matrix), "| BFT (list):", bft(0, nbr_list))
print("DFT (matrix):", dft(0, nbr_matrix), "| DFT (list):", dft(0, nbr_list))
```

**Output**

```
Adjacency matrix:
   [0, 1, 1, 0, 0]
   [1, 0, 0, 1, 0]
   [1, 0, 0, 1, 0]
   [0, 1, 1, 0, 1]
   [0, 0, 0, 1, 0]
Adjacency list  : [[1, 2], [0, 3], [0, 3], [1, 2, 4], [3]]
BFT (matrix): [0, 1, 2, 3, 4] | BFT (list): [0, 1, 2, 3, 4]
DFT (matrix): [0, 1, 3, 2, 4] | DFT (list): [0, 1, 3, 2, 4]
```

**Result:** Both representations give identical BFT and DFT orders.

---

## Experiment 4: Bi-connected Components

**Aim:** Find the bi-connected components (and articulation points) of a graph.

**Algorithm (Hopcroft–Tarjan)**
1. Run DFS and keep `disc[u]` (discovery time) and `low[u]` (the earliest discovery time reachable from u's subtree using at most one back edge).
2. Push each tree edge and back edge on an edge stack.
3. After returning from child `v` of `u`, if `low[v] >= disc[u]`, then `u` is an articulation point (for the root, this applies when it has more than one child). Pop edges until `(u,v)` is popped; those edges form one bi-connected component.

**Complexity:** O(V + E).

**Program**

```python
import sys; sys.setrecursionlimit(10000)

def bcc(n, edges):
    g = [[] for _ in range(n)]
    for u, v in edges: g[u].append(v); g[v].append(u)
    disc = [-1]*n; low = [0]*n; st = []; comps = []; aps = set(); t = [0]
    def dfs(u, p):
        disc[u] = low[u] = t[0]; t[0] += 1; ch = 0
        for v in g[u]:
            if v == p: continue
            if disc[v] == -1:
                ch += 1; st.append((u, v)); dfs(v, u); low[u] = min(low[u], low[v])
                if low[v] >= disc[u]:
                    if p != -1 or ch > 1: aps.add(u)
                    c = []
                    while True:
                        e = st.pop(); c.append(e)
                        if e == (u, v): break
                    comps.append(c)
            elif disc[v] < disc[u]:
                st.append((u, v)); low[u] = min(low[u], disc[v])
    for i in range(n):
        if disc[i] == -1: dfs(i, -1)
    return comps, aps

edges = [(0,1), (1,2), (2,0), (1,3), (3,4), (4,5), (5,3)]
comps, aps = bcc(6, edges)
for i, c in enumerate(comps, 1):
    print(f"Component {i}: vertices {sorted({x for e in c for x in e})}  edges {c}")
print("Articulation points:", sorted(aps))
```

**Output**

```
Component 1: vertices [3, 4, 5]  edges [(5, 3), (4, 5), (3, 4)]
Component 2: vertices [1, 3]  edges [(1, 3)]
Component 3: vertices [0, 1, 2]  edges [(2, 0), (1, 2), (0, 1)]
Articulation points: [1, 3]
```

**Result:** The graph has 3 bi-connected components, joined at articulation points 1 and 3.

---

## Experiment 5: Quick Sort vs Merge Sort

**Aim:** Implement Quick Sort and Merge Sort and observe execution time for various input sizes in the best, average and worst cases.

**Algorithm**
- **Quick Sort:** pick the first element as pivot, partition into smaller and larger parts, and sort each recursively.
  - *Best case:* the pivot is always the median → O(n log n). The input is built so it is.
  - *Average case:* random input → O(n log n).
  - *Worst case:* an already sorted input with a first-element pivot → O(n²).
- **Merge Sort:** split in half, sort each half, and merge. It is O(n log n) in all cases.

**Program**

```python
import random, time, sys
sys.setrecursionlimit(20000)

def quick(a):
    if len(a) < 2: return a
    p = a[0]
    return quick([x for x in a[1:] if x < p]) + [p] + quick([x for x in a[1:] if x >= p])

def merge_sort(a):
    if len(a) < 2: return a
    m = len(a)//2; l, r = merge_sort(a[:m]), merge_sort(a[m:]); out = []; i = j = 0
    while i < len(l) and j < len(r):
        if l[i] <= r[j]: out.append(l[i]); i += 1
        else: out.append(r[j]); j += 1
    return out + l[i:] + r[j:]

def best(a):                       # arrange sorted list so the first element is always the median
    if len(a) < 3: return a
    m = len(a)//2; return [a[m]] + best(a[:m]) + best(a[m+1:])

def ms(f, a):
    s = time.perf_counter(); f(a); return (time.perf_counter() - s) * 1000

print(f"{'n':>6} {'case':>8} {'Quick(ms)':>10} {'Merge(ms)':>10}")
for n in (1000, 2000, 4000):
    s = list(range(n)); r = random.sample(s, n)
    for name, a in (("Best", best(s)), ("Average", r), ("Worst", s)):
        print(f"{n:>6} {name:>8} {ms(quick, a):>10.2f} {ms(merge_sort, a):>10.2f}")
```

**Output** *(times vary by machine)*

```
     n     case  Quick(ms)  Merge(ms)
  1000     Best       0.91       1.83
  1000  Average       1.58       2.24
  1000    Worst      33.08       0.86
  2000     Best       1.33       2.59
  2000  Average       2.01       3.07
  2000    Worst      95.69       1.72
  4000     Best       2.37       5.05
  4000  Average       4.20       6.11
  4000    Worst     382.32       4.00
```

**Result:** Quick Sort's time grows roughly quadratically in the worst case (doubling n about quadruples the time) and n log n in the best and average cases. Merge Sort stays n log n in every case.

---

## Experiment 6: Single Source Shortest Paths – Matrix vs List

**Aim:** Compare the performance of Dijkstra's greedy algorithm when the graph is stored as an adjacency matrix and as adjacency lists.

**Algorithm**
1. Set `dist[source] = 0` and all other distances to ∞.
2. Repeatedly pick the unfinalised vertex `u` with the smallest distance, finalise it, and relax every edge `(u, v)`.
3. **Matrix:** a linear scan finds the minimum and a row scan finds the neighbours → O(V²).
4. **List + min-heap:** the heap finds the minimum and only real edges are scanned → O((V+E) log V).

**Program**

```python
import heapq, random, time

V = 1500; INF = float('inf'); random.seed(1)
M = [[INF]*V for _ in range(V)]; L = [[] for _ in range(V)]
for u in range(V):                       # sparse graph, about 4 edges per vertex
    for _ in range(4):
        v = random.randrange(V)
        if v != u and M[u][v] == INF: w = random.randint(1, 20); M[u][v] = w; L[u].append((v, w))

def dij_matrix(s):
    d = [INF]*V; d[s] = 0; done = [False]*V
    for _ in range(V):
        u = min((i for i in range(V) if not done[i]), key=lambda i: d[i]); done[u] = True
        if d[u] == INF: break
        for v in range(V):
            if d[u] + M[u][v] < d[v]: d[v] = d[u] + M[u][v]
    return d

def dij_list(s):
    d = [INF]*V; d[s] = 0; pq = [(0, s)]
    while pq:
        du, u = heapq.heappop(pq)
        if du > d[u]: continue
        for v, w in L[u]:
            if du + w < d[v]: d[v] = du + w; heapq.heappush(pq, (d[v], v))
    return d

t = time.perf_counter(); a = dij_matrix(0); tm = time.perf_counter() - t
t = time.perf_counter(); b = dij_list(0);   tl = time.perf_counter() - t
print(f"V={V}, E={sum(map(len, L))}")
print(f"Adjacency matrix  O(V^2)         : {tm*1000:8.2f} ms")
print(f"Adjacency list    O((V+E)log V)  : {tl*1000:8.2f} ms")
print("Both give same distances:", a == b, "| dist[1..5] =", a[1:6])
```

**Output**

```
V=1500, E=5994
Adjacency matrix  O(V^2)         :   301.58 ms
Adjacency list    O((V+E)log V)  :     2.17 ms
Both give same distances: True | dist[1..5] = [34, 52, 43, 44, 42]
```

**Result:** Both representations give the same shortest distances. The adjacency list with a heap is much faster on sparse graphs. The matrix version only becomes competitive for dense graphs.

---

## Experiment 7: Job Sequencing with Deadlines

**Aim:** Schedule unit-time jobs with deadlines to maximise total profit using the greedy strategy.

**Algorithm**
1. Sort the jobs by profit in descending order.
2. For each job, place it in the latest free slot at or before its deadline.
3. If no such slot is free, discard the job.

**Complexity:** O(n²) with this simple slot search.

**Program**

```python
jobs = [('J1', 2, 100), ('J2', 1, 19), ('J3', 2, 27), ('J4', 1, 25), ('J5', 3, 15)]  # (id, deadline, profit)
jobs.sort(key=lambda j: -j[2])
slot = [None] * (max(j[1] for j in jobs) + 1)
for name, d, p in jobs:
    for t in range(d, 0, -1):
        if slot[t] is None: slot[t] = (name, p); break
sel = [s for s in slot[1:] if s]
print("Schedule (slot order):", [s[0] for s in sel])
print("Total profit:", sum(s[1] for s in sel))
```

**Output**

```
Schedule (slot order): ['J3', 'J1', 'J5']
Total profit: 142
```

**Result:** The optimal schedule is J3 → J1 → J5, giving a maximum profit of 142.

---

## Experiment 8: Knapsack using Greedy Strategy (Fractional)

**Aim:** Find the optimal solution of the (fractional) knapsack problem using the greedy method.

**Algorithm**
1. Compute the ratio `value/weight` for each item.
2. Sort the items by ratio in descending order.
3. Take whole items while they fit, then take a fraction of the next item to fill the remaining capacity.

**Complexity:** O(n log n). The greedy choice is optimal for the fractional version only.

**Program**

```python
items = [(60, 10), (100, 20), (120, 30)]       # (value, weight)
W = 50; total = 0
for v, w in sorted(items, key=lambda x: -x[0]/x[1]):
    take = min(w, W); total += v * take / w; W -= take
    print(f"item(v={v}, w={w}) -> fraction taken = {take/w:.2f}")
    if W == 0: break
print("Maximum profit:", total)
```

**Output**

```
item(v=60, w=10) -> fraction taken = 1.00
item(v=100, w=20) -> fraction taken = 1.00
item(v=120, w=30) -> fraction taken = 0.67
Maximum profit: 240.0
```

**Result:** The optimal profit for the fractional knapsack with capacity 50 is 240.

---

## Experiment 9: 0/1 Knapsack using Dynamic Programming

**Aim:** Solve the 0/1 knapsack problem using dynamic programming.

**Algorithm**
1. Let `dp[i][c]` be the best value using the first `i` items with capacity `c`.
2. `dp[i][c] = max(dp[i-1][c], dp[i-1][c-w_i] + v_i)` if `w_i <= c`, otherwise `dp[i-1][c]`.
3. Trace back from `dp[n][W]` to find the chosen items.

**Complexity:** O(nW) time and space.

**Program**

```python
def knapsack(v, w, W):
    n = len(v); dp = [[0]*(W+1) for _ in range(n+1)]
    for i in range(1, n+1):
        for c in range(W+1):
            dp[i][c] = dp[i-1][c]
            if w[i-1] <= c: dp[i][c] = max(dp[i][c], dp[i-1][c-w[i-1]] + v[i-1])
    c, chosen = W, []
    for i in range(n, 0, -1):                  # trace back
        if dp[i][c] != dp[i-1][c]: chosen.append(i); c -= w[i-1]
    return dp[n][W], chosen[::-1]

val, items = knapsack([60, 100, 120], [10, 20, 30], 50)
print("Maximum value:", val, "| items chosen (1-indexed):", items)
```

**Output**

```
Maximum value: 220 | items chosen (1-indexed): [2, 3]
```

**Result:** The maximum value is 220, by choosing items 2 and 3. Unlike the fractional greedy answer (240), 0/1 items cannot be split.

---

## Experiment 10: N-Queens using Backtracking

**Aim:** Place N queens on an N×N board so that no two attack each other.

**Algorithm**
1. Place one queen per row, trying each column from left to right.
2. A column is safe if no earlier queen shares the column or a diagonal (`|c - c'| == r - r'`).
3. If a row has no safe column, backtrack to the previous row and move that queen.

**Complexity:** exponential in the worst case, with heavy pruning.

**Program**

```python
def queens(n):
    sols, cols = [], []
    ok = lambda r, c: all(c != cc and abs(c - cc) != r - rr for rr, cc in enumerate(cols))
    def place(r):
        if r == n: sols.append(cols[:]); return
        for c in range(n):
            if ok(r, c): cols.append(c); place(r + 1); cols.pop()      # choose, explore, un-choose
    place(0); return sols

for n in (4, 6, 8): print(f"N={n}: {len(queens(n))} solutions")
print("\nFirst solution for N=4:")
for c in queens(4)[0]: print(" ".join("Q" if i == c else "." for i in range(4)))
```

**Output**

```
N=4: 2 solutions
N=6: 4 solutions
N=8: 92 solutions

First solution for N=4:
. Q . .
. . . Q
Q . . .
. . Q .
```

**Result:** The program finds every valid arrangement (92 for N=8) and displays the first one.

---

## Experiment 11: 0/1 Knapsack using Backtracking

**Aim:** Solve the 0/1 knapsack problem with backtracking, pruning with an upper bound.

**Algorithm**
1. Sort the items by `value/weight` in descending order.
2. Explore a binary state-space tree: at each item, either include it (if it fits) or exclude it.
3. Compute an upper bound (the fractional-knapsack value of the remaining items). If `bound <= best`, prune the branch.
4. Update `best` whenever a better feasible value is reached.

**Complexity:** O(2ⁿ) worst case, much less in practice due to pruning.

**Program**

```python
v = [40, 42, 25, 12]; w = [4, 7, 5, 3]; W = 10
idx = sorted(range(len(v)), key=lambda i: -v[i]/w[i])
V, Wt = [v[i] for i in idx], [w[i] for i in idx]
best, pick = 0, []

def bound(i, wt, val):                      # fractional upper bound
    for j in range(i, len(V)):
        if wt + Wt[j] <= W: wt += Wt[j]; val += V[j]
        else: return val + (W - wt) * V[j] / Wt[j]
    return val

def bt(i, wt, val, ch):
    global best, pick
    if val > best: best, pick = val, ch
    if i == len(V) or bound(i, wt, val) <= best: return        # prune
    if wt + Wt[i] <= W: bt(i + 1, wt + Wt[i], val + V[i], ch + [idx[i] + 1])  # include
    bt(i + 1, wt, val, ch)                                                     # exclude

bt(0, 0, 0, [])
print("Maximum profit:", best, "| items chosen (1-indexed):", sorted(pick))
```

**Output**

```
Maximum profit: 65 | items chosen (1-indexed): [1, 3]
```

**Result:** The optimal 0/1 knapsack profit is 65, obtained with items 1 and 3.

---

## Experiment 12: Travelling Salesperson Problem using Branch and Bound

**Aim:** Find the minimum-cost tour that visits every city exactly once and returns to the start, using branch and bound.

**Algorithm**
1. Each node of the search tree is a partial path starting at city 0.
2. **Bound:** `cost so far + sum of the cheapest outgoing edge of every city not yet left`. This is a valid lower bound on any completion.
3. Use a priority queue (best-first search) ordered by the lower bound.
4. Discard (prune) any node whose bound is at least the best complete tour found so far.
5. When a path covers all cities, add the return edge and update the best tour.

**Complexity:** O(n!) worst case, but the bound prunes most branches.

**Program**

```python
import heapq

def tsp(c):
    n = len(c); mn = [min(c[i][j] for j in range(n) if j != i) for i in range(n)]
    pq = [(sum(mn), 0, [0])]; best, path = float('inf'), None
    while pq:
        lb, cost, p = heapq.heappop(pq)
        if lb >= best: continue                                   # prune
        if len(p) == n:
            tot = cost + c[p[-1]][0]
            if tot < best: best, path = tot, p + [0]
            continue
        for j in range(n):
            if j not in p:
                nc = cost + c[p[-1]][j]
                lb2 = nc + sum(mn[k] for k in range(n) if k not in p)   # branch + bound
                if lb2 < best: heapq.heappush(pq, (lb2, nc, p + [j]))
    return best, path

cost = [[0, 10, 15, 20],
        [10, 0, 35, 25],
        [15, 35, 0, 30],
        [20, 25, 30, 0]]
best, path = tsp(cost)
print("Minimum tour cost:", best)
print("Tour:", " -> ".join(map(str, path)))
```

**Output**

```
Minimum tour cost: 80
Tour: 0 -> 1 -> 3 -> 2 -> 0
```

**Result:** The minimum tour cost is 80, via the tour 0 → 1 → 3 → 2 → 0.

---

*End of manual.*
