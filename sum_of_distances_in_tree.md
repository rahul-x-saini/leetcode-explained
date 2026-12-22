# Sum of Distances in Tree

LeetCode: https://leetcode.com/problems/sum-of-distances-in-tree/

---

## Problem Statement

You are given a **tree** with `n` nodes, labelled `0` to `n - 1`. For **every** node, find the total distance from that node to all other nodes.

**Inputs**

- `n`: the number of nodes.
- `edges`: a list of pairs. `edges[i] = [a, b]` means there is an edge between `a` and `b`.

**Rules**

- The tree is connected and has no cycles.
- There are exactly `n - 1` edges.
- Edges work in both directions.
- The distance between two nodes is the number of edges on the path between them.
- Return an array `ans`, where `ans[i]` is the sum of distances from node `i`.

**Examples**

| `n` | `edges` | Output |
|-----|---------|--------|
| 6 | `[[0,1],[0,2],[2,3],[2,4],[2,5]]` | `[8,12,6,10,10,10]` |
| 1 | `[]` | `[0]` |
| 2 | `[[1,0]]` | `[1,1]` |
| 3 | `[[0,1],[1,2]]` | `[3,2,3]` |

**Constraints**

- `1 <= n <= 3 * 10^4`
- `edges.length == n - 1`
- `0 <= a, b < n` and `a != b`
- The input is always a valid tree.

> Check the LeetCode page for the exact wording. This is a
> summary in my own words.

---

## How to Think

1. **This is a tree DP problem.**
   We need an answer for every node. Neighbouring nodes should have closely related answers.

2. **The constraints rule out brute force.**
   Running a DFS from every node costs `O(n^2)`. With `n = 30,000`, that is about `900,000,000` node visits. We want `O(n)`.

3. **One answer is easy to get.**
   A single DFS from node `0` can add up the depth of every node. That total is `ans[0]`.

4. **Key observation: move across one edge.**
   Suppose we move from `node` to its `child`.
   - Every node inside the child's subtree gets **1 step closer**.
   - Every other node gets **1 step farther**.

5. **So we only need subtree sizes.**
   If the child's subtree has `s` nodes (child included):

   `ans[child] = ans[node] - s + (n - s) = ans[node] + n - 2 * s`

6. **Watch the meaning of `count`.**
   In this code, `count[node]` is the number of nodes **below** `node`. It does not include `node` itself. So the subtree size is `1 + count[child]`.

7. **Order matters.**
   The first DFS works bottom-up, because a parent needs its children's sizes. The second DFS works top-down, because a child needs its parent's answer.

8. **Hand check on example 1.**

```
        0
       / \
      1   2
        / | \
       3  4  5
```

   - Depths from `0`: node `1` is 1, node `2` is 1, nodes `3`, `4`, `5` are 2.
   - `ans[0] = 1 + 1 + 2 + 2 + 2 = 8`
   - Node `2` has subtree size 4. So `ans[2] = 8 + 6 - 2 * 4 = 6`
   - Node `1` has subtree size 1. So `ans[1] = 8 + 6 - 2 * 1 = 12`
   - Node `3` hangs below `2`. So `ans[3] = 6 + 6 - 2 * 1 = 10`
   - Nodes `4` and `5` are the same as `3`, so both are `10`.

---

## How to Break the Problem

1. Turn `edges` into an adjacency list.
2. Root the tree at node `0`.
3. First DFS: compute `ans[0]` and every `count[node]`.
4. Second DFS: compute each child's answer from its parent's answer.
5. Return `ans`.

---

## How to Build the Solution

### Step 1: First DFS, add up the depths

`firstDfs` visits every node once and carries its `depth` from the root. Each node adds its depth to `ans[0]`.

```cpp
ans[0] += depth;
```

### Step 1b: Count the nodes below each node

The same DFS returns the size of each subtree.

```cpp
int size = 0;
for(int child : adj[node]){
    if(child == parent) continue;
    size += firstDfs(child, node, depth + 1, ans, count, adj);
}
count[node] = size;
return size + 1;
```

- `size` starts at `0`, so it counts only the nodes below.
- `count[node]` stores that number.
- The function returns `size + 1` so the parent also counts this node.
- We use `continue`, not `break`. We only skip the edge going back up. Other children may still come after it in the list.
- **Base case:** a leaf has no child to visit. It stores `0` and returns `1`.

### Why do we need `parent`?

Each edge is stored in both directions. Without the `parent` check, the DFS would walk back and forth forever. A tree has no cycles, so this check is enough. No `visited` array is needed.

### Step 2: Second DFS, move the answer downwards

`secondDfs` starts at the root, where `ans[0]` is already correct.

```cpp
ans[child] = ans[node] + n - 2 * (1 + count[child]);
secondDfs(child, node, n, ans, count, adj);
```

- `1 + count[child]` is the number of nodes that get closer.
- Adding `n` and subtracting twice that number handles both groups at once.
- `ans[child]` is set **before** the recursive call, because the grandchildren depend on it.
- The recursion stops at leaves, since they have no children.

### Step 3: Put it together

`sumOfDistancesInTree` does the following:

1. Build `adj`, adding each edge in both directions.
2. Create `count` and `ans` with `n` zeros each.
3. Call `firstDfs(0, -1, 0, ...)`. The `-1` means the root has no parent.
4. Call `secondDfs(0, -1, n, ...)`.
5. Return `ans`.

There are no class member variables, so nothing needs to be reset between test cases. There is no backtracking either. Nothing has to be undone.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/sum_of_distances_in_tree.cpp

---

## Complexity

- **Time:** `O(n)`.
  - Building `adj` handles `n - 1` edges.
  - Each DFS visits `n` nodes and looks at `2 * (n - 1)` list entries.
  - For `n = 30,000`, each DFS does about `30,000` calls and `59,998` neighbour checks.
- **Worst case:** still `O(n)`. The tree shape does not change the total work.
- **Space:** `O(n)` for `adj`, `count`, `ans` and the recursion stack.
  - A chain-shaped tree gives the deepest recursion, up to `30,000` frames.
- **Overflow:** the largest possible answer is for the end of a chain: `30,000 * 29,999 / 2 = 449,985,000`. This fits in `int`.

This is easily fast enough for the constraints.

---

## Things to Remember

- **Two passes:** bottom-up for subtree sizes, then top-down for answers.
- Crossing an edge to a child changes the answer by `n - 2 * subtree_size`.
- `count[node]` **excludes** the node itself, so use `1 + count[child]`.
- Skip the parent with `continue`, not `break`.
- Set `ans[child]` before recursing into it.
- `n = 1` has no edges. The answer is `[0]`.
- When every node needs an answer, think about **rerooting** instead of repeating a DFS `n` times.
