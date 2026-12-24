# Number of Increasing Paths in a Grid

LeetCode: https://leetcode.com/problems/number-of-increasing-paths-in-a-grid/

---

## Problem Statement

You are given an `m x n` grid of numbers. Count all the paths in which the values **strictly increase** at every step.

Inputs:

- `grid`: a 2D array. `grid[i][j]` is the value of the cell in row `i`, column `j`.

Rules:

- A path can **start** at any cell and **end** at any cell.
- You can move up, down, left or right. No diagonal moves.
- The next value must be **greater** than the current value. Equal is not allowed.
- A single cell is also a path.
- Two paths are different if their sequence of cells is different.
- The count can be huge, so return it modulo `10^9 + 7`.

Examples:

| `grid` | Output | Why |
|---|---|---|
| `[[1,1],[3,4]]` | `8` | 4 single cells and 4 longer paths |
| `[[1],[2]]` | `3` | `1`, `2`, `1 -> 2` |
| `[[1,2],[3,4]]` | `10` | worked out below |
| `[[2,2],[2,2]]` | `4` | no moves, only single cells |

Constraints:

- `m == grid.length`, `n == grid[i].length`
- `1 <= m, n <= 1000`
- `1 <= m * n <= 100000`
- `1 <= grid[i][j] <= 100000`

> Check the LeetCode page for the exact wording. This is a
> summary in my own words.

---

## How to Think

1. **This is a counting problem on a grid.** We do not need to list the paths. We only need how many there are.

2. **Brute force is too slow.** There are up to `100000` cells, and the number of paths can be exponential. We cannot walk every path one by one.

3. **Count paths by their starting cell.** Every path has exactly one start. If we know the count for each start, the answer is the sum.

4. **A path from a cell is simple to describe.** Either stop at this cell (1 path), or move to a bigger neighbour and continue with any path from there.

5. **The same cell is reached many times.** Its count never changes, so compute it once and store it. This is memoization.

6. **No visited array is needed.** Values strictly increase, so a path can never return to an earlier cell. There are no cycles.

7. **Check one example by hand.** Take `[[1,2],[3,4]]`.

| Start value | Bigger neighbours | Paths from it |
|---|---|---|
| `4` | none | `1` |
| `2` | `4` | `1 + 1 = 2` |
| `3` | `4` | `1 + 1 = 2` |
| `1` | `2`, `3` | `1 + 2 + 2 = 5` |

Total is `1 + 2 + 2 + 5 = 10`.

---

## How to Break the Problem

1. Find a way to visit the four neighbours of a cell.
2. Count the increasing paths that start at one cell.
3. Store that count so it is not computed again.
4. Add the counts of all cells.
5. Apply the modulo after every addition.

---

## How to Build the Solution

### Step 1: Set up the modulo and directions

```cpp
int mod = 1e9 + 7;
int dr[4] = {-1, 1, 0, 0};
int dc[4] = {0, 0, -1, 1};
```

`dr[k]` and `dc[k]` together give one move: up, down, left, right. One loop over `k` then handles all four neighbours.

### Step 2: Define what `dfs` returns

`dfs(i, j, ...)` returns **the number of increasing paths that start at cell `(i, j)`**.

`mem[i][j]` stores this answer.

### Step 3: Return a stored answer

```cpp
if(mem[i][j] != 0) return mem[i][j];
```

`mem` starts with all zeros. A computed cell has at least 1 path (itself), so `0` is used to mean "not computed yet".

### Step 4: Count the cell itself

```cpp
mem[i][j] = 1;
```

This is the path that starts and stops at `(i, j)`.

### Step 5: Extend to bigger neighbours

```cpp
if(r >= 0 && r < m && c >= 0 && c < n && grid[r][c] > grid[i][j]) {
    mem[i][j] = (mem[i][j] + dfs(r, c, m, n, grid, mem)) % mod;
}
```

- The bounds checks come **first**. This way `grid[r][c]` is never read outside the grid.
- `>` and not `>=`, because the path must strictly increase.
- Every path from the neighbour becomes one new path from `(i, j)`, by putting `(i, j)` in front of it. So we add the neighbour's count.

**Base case:** a cell with no bigger neighbour makes no recursive call. It returns `1`.

**Backtracking:** there is nothing to undo. No state is marked while going down, because a path cannot loop.

### Why do we need `mem`?

Many cells can lead into the same bigger cell. Without `mem`, everything after that cell would be explored again each time. With `mem`, each cell is expanded once.

### Step 6: Put it together

```cpp
ans = (ans + dfs(i, j, m, n, grid, mem)) % mod;
```

1. Read the sizes `m` and `n`.
2. Create `mem` with all zeros. It is local to `countPaths`, so no manual reset is needed between test cases.
3. Call `dfs` from every cell, because a path can start anywhere.
4. Add each result to `ans` with modulo, and return `ans`.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/number_of_increasing_paths_in_a_grid.cpp

---

## Complexity

- **Time:** `O(m * n)`. There are at most `100000` states. Each checks 4 neighbours, so about `400000` checks.
- **Repeat calls:** a stored cell returns in `O(1)`.
- **Space:** `O(m * n)` for `mem`.
- **Recursion depth:** up to `O(m * n)` in the worst case, when one long increasing chain snakes through the grid.

This is easily fast enough for the constraints.

---

## Things to Remember

- Define `dfs` clearly: paths **starting** at this cell.
- A single cell counts as a path, so start with `1`.
- Use strictly greater. Equal values cannot be connected.
- Strictly increasing moves mean no cycles and no visited array.
- Check bounds before reading `grid[r][c]`.
- Take the modulo after every addition, inside `dfs` and in the final sum.
- Start the DFS from every cell, not only from the smallest one.

---

## A Note on the Code

The solution is correct and optimal in time. One small point: `0` marks "not computed", but a real count could also become `0` after the modulo. The answer would still be correct, and that cell would only be computed again when visited. This is very unlikely. Filling `mem` with `-1` and checking `!= -1` removes the doubt.
