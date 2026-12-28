# Largest Color Value in a Directed Graph

LeetCode: https://leetcode.com/problems/largest-color-value-in-a-directed-graph/

---

## Problem Statement

You get a directed graph. Every node has a color, written as a lowercase letter.

For any path, count how many times each color appears on it. The **color value** of the path is the count of its most frequent color. Return the largest color value over all paths.

**Inputs**

- `colors`: a string. `colors[i]` is the color of node `i`.
- `edges`: a list of pairs. `[a, b]` means there is an edge from `a` to `b`.

**Rules**

- A path follows edges only in their direction.
- A single node is also a path.
- You only count the most frequent color on the path, not all nodes.
- If the graph has a cycle, return `-1`.

**Examples**

| `colors` | `edges` | Output | Why |
|---|---|---|---|
| `"abaca"` | `[[0,1],[0,2],[2,3],[3,4]]` | `3` | Path 0 → 2 → 3 → 4 has three `a` nodes |
| `"a"` | `[[0,0]]` | `-1` | A self-loop is a cycle |
| `"aaa"` | `[[0,1],[1,2]]` | `3` | The whole chain is `a` |
| `"abc"` | `[]` | `1` | Each node is its own path |

**Constraints**

- `n == colors.length`, `m == edges.length`
- `1 <= n <= 10^5`
- `0 <= m <= 10^5`
- `colors` has only lowercase English letters
- `0 <= a, b < n`

> Check the LeetCode page for the exact wording. This is a
> summary in my own words.

---

## How to Think

1. **This is DP on a directed graph.** We want the best value over many paths, and paths share nodes. So we should reuse results.
2. **The constraints rule out trying every path.** A graph can have a huge number of paths. With `n` and `m` up to `10^5`, we need about linear time.
3. **There are only 26 colors.** For every node we can store one count per color. That is cheap.
4. **The key idea.** Let `dp[u][c]` be the largest number of nodes of color `c` on any path ending at `u`. It depends only on the nodes that point to `u`.
5. **Order matters.** A node must be processed after all its parents. That is exactly a **topological sort**.
6. **Cycles come for free.** In Kahn's algorithm, nodes on a cycle never reach indegree `0`. If we process fewer than `n` nodes, there is a cycle.
7. **Trap: do not keep only one best color per node.** A color that is behind now can win later. Keep all 26 counts.
8. **Worked check** with `colors = "abaca"`:

| Node processed | Color | Best counts ending here | `ans` |
|---|---|---|---|
| 0 | a | a=1 | 1 |
| 1 | b | a=1, b=1 | 1 |
| 2 | a | a=2 | 2 |
| 3 | c | a=2, c=1 | 2 |
| 4 | a | a=3, c=1 | 3 |

The answer is `3`.

---

## How to Break the Problem

1. Build the adjacency list and count indegrees.
2. Create the `dp` table with 26 counts per node.
3. Start a queue with all nodes of indegree `0`.
4. Process nodes in topological order and add each node's own color.
5. Update the answer.
6. Pass the counts to the neighbours.
7. Detect a cycle and return.

---

## How to Build the Solution

### Step 1: Build the graph

`adj[u]` holds the nodes that `u` points to. `indegree[v]` is the number of edges coming into `v`.

```cpp
adj[e[0]].push_back(e[1]);
indegree[e[1]]++;
```

### Step 2: Create the DP table

```cpp
vector<vector<int>> dp(n, vector<int>(26, 0));
```

**Why do we need `dp`?** Many paths can reach the same node. We do not store the paths. We only store the best count for each color.

Before node `u` is processed, `dp[u]` holds the best counts from its parents. It does not include `u` yet.

### Step 3: Push the starting nodes

```cpp
if(indegree[i] == 0) q.push(i);
```

These nodes have no parents, so their counts are already final. This is the **base case**: all zeros, plus their own color.

### Step 4: Process a node

```cpp
visited++;
dp[u][colors[u] - 'a']++;
```

`colors[u] - 'a'` turns a letter into an index from `0` to `25`.

The own color is added **when the node is popped**. At that moment every parent has already sent its counts. So each node is counted once per path.

### Step 4b: Update the answer

```cpp
ans = max(ans, dp[u][c]);
```

This runs for all 26 colors. The best path can end at any node, not only at a node with no outgoing edges.

### Step 5: Pass counts to neighbours

```cpp
dp[v][c] = max(dp[v][c], dp[u][c]);
indegree[v]--;
if(indegree[v] == 0) q.push(v);
```

We use `max`, not `+`. A path comes into `v` through **one** parent. Adding the parents together would mix different paths.

Each color takes its own maximum. Different colors may come from different parents. This is fine, because the answer only looks at one color at a time.

`v` enters the queue only after its last parent is done.

### Step 6: Put it together

1. Read `n` and build `adj` and `indegree`.
2. Set up `dp`, the queue, `ans = 0` and `visited = 0`.
3. Pop nodes until the queue is empty.
4. For each node, count its color, update `ans`, and update its neighbours.
5. Return `-1` if `visited != n`, else return `ans`.

All variables are local, so nothing needs a reset between test cases.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/largest_color_value_in_a_directed_graph.cpp

---

## Complexity

**Time:** `O(26 * (n + m))`

- Each node is popped at most once and checks 26 colors: up to `10^5 * 26 = 2.6 * 10^6`.
- Each edge is used at most once and merges 26 colors: up to `2.6 * 10^6`.
- Together that is about `5.2 * 10^6` basic steps, plus building the graph and the table.

The worst case is a graph with no cycle where every node gets processed. With a cycle, some nodes are never popped, so the loop does less work. The setup cost stays the same.

**Space:** `O(26 * n + m)`

- `dp` holds up to `2.6 * 10^6` integers, about 10 MB of data plus vector overhead.
- `adj` takes `O(n + m)`.
- `indegree` and the queue take `O(n)`.
- There is no recursion, so no recursion stack.

This is fast enough for the given constraints.

---

## Things to Remember

- `dp[u][c]` means the best count of color `c` on a path **ending** at `u`.
- Merge parents with `max`, never with addition.
- Add the node's own color after all parents have been merged.
- Keep all 26 counts, not only the current winner.
- `visited != n` means there is a cycle.
- A self-loop is also a cycle. Its indegree never drops to `0`.

---

## A Note on the Code

The code is correct. One small improvement is possible in Step 4b. It is enough to check only the node's own color:

```cpp
ans = max(ans, dp[u][colors[u] - 'a']);
```

Take the best path and cut it after the last node of its winning color. The value stays the same, and the path now ends on that color. This removes one loop of 26 per node. The overall time complexity does not change.
