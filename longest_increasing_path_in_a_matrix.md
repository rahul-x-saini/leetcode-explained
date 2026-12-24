# Longest Increasing Path in a Matrix

LeetCode: https://leetcode.com/problems/longest-increasing-path-in-a-matrix/

---

## Problem Statement

You get a grid of numbers. Find the length of the longest path where every next number is **strictly bigger** than the one before it.

**Input**

- `matrix`: an `m x n` grid of non-negative integers.

**Rules**

- You can start from any cell.
- From a cell, you can move up, down, left or right.
- No diagonal moves and no going outside the grid.
- The next value must be greater than the current one. Equal is not allowed.
- The length of a path is the number of cells in it.

**Examples**

| `matrix` | Output | One longest path |
|---|---|---|
| `[[9,9,4],[6,6,8],[2,1,1]]` | `4` | 1 → 2 → 6 → 9 |
| `[[3,4,5],[3,2,6],[2,2,1]]` | `4` | 3 → 4 → 5 → 6 |
| `[[1,2],[4,3]]` | `4` | 1 → 2 → 3 → 4 |
| `[[7,7,7]]` | `1` | 7 |

**Constraints**

- `m == matrix.length`, `n == matrix[i].length`
- `1 <= m, n <= 200`
- `0 <= matrix[i][j] <= 2^31 - 1`

> Check the LeetCode page for the exact wording. This is a summary in my own words.

---

## How to Think

1. **This is a longest path problem on a graph.**
   Each cell is a node. There is an edge from a cell to a neighbour if the neighbour is bigger.

2. **The graph has no cycles.**
   Values only go up along a path, so you can never return to a cell. That is why we need no `visited` array.

3. **The constraints rule out trying every path.**
   There can be 40,000 cells, and the number of different paths can grow exponentially. We must not repeat work.

4. **The key observation: the best path from a cell never changes.**
   It does not matter how you reached the cell. The next moves depend only on its value and its neighbours. So compute it once and save it.

5. **The answer for a cell comes from its bigger neighbours.**
   It is `1 + the best answer among bigger neighbours`. If there is no bigger neighbour, it is `1`.

6. **Watch the trap with equal values.**
   The check must be `>`, not `>=`. With `>=`, two equal cells would call each other forever.

7. **Check one example by hand.**
   Take the first example:

```
9 9 4
6 6 8
2 1 1
```

Start at the `1` in the bottom middle. It has two bigger neighbours:

- The `2` on its left goes 2 → 6 → 9, so its value is `3`.
- The `6` above it can go to `9` or `8`, so its value is `2`.

The answer for the `1` is `1 + max(3, 2) = 4`.

The best length starting at every cell is:

```
1 1 2
2 2 1
3 4 2
```

The largest number in this table is `4`.

---

## How to Break the Problem

1. Define what one state means: the longest increasing path **starting** at cell `(r, c)`.
2. Look at the four neighbours of that cell.
3. Move only to neighbours that are inside the grid and bigger.
4. Save the result of each cell so it is computed once.
5. Try every cell as the starting point and keep the maximum.

---

## How to Build the Solution

### Step 1: Store the four directions

Two small arrays describe the moves: up, down, left, right.

```cpp
int dr[4] = {-1, 1, 0, 0};
int dc[4] = {0, 0, -1, 1};
```

For direction `i`, the neighbour is `(r + dr[i], c + dc[i])`. One loop then replaces four nearly identical blocks of code.

### Step 2: Why do we need `dp`?

`dp[r][c]` holds the longest increasing path that starts at `(r, c)`.

```cpp
if(dp[r][c] != 0) return dp[r][c];
```

`0` means "not computed yet". This is safe because every real answer is at least `1`.

### Step 3: Start with the cell itself

```cpp
int best = 1;
```

A single cell is already a path of length `1`. This also covers the **base case**. If no neighbour is bigger, there are no more recursive calls and `1` is returned.

### Step 4: Explore the valid neighbours

```cpp
if(nr >= 0 && nr < m && nc >= 0 && nc < n && matrix[nr][nc] > matrix[r][c]){
    best = max(best, 1 + dfs(nr, nc, m, n, matrix, dp));
}
```

- The bounds checks come **first**. This stops us from reading outside the grid.
- `matrix[nr][nc] > matrix[r][c]` allows only increasing moves.
- `1 +` counts the current cell.
- `max` keeps the best of the four choices.

There is **nothing to undo** here. We never mark or change a cell, so no backtracking is needed.

### Step 5: Save and return

```cpp
return dp[r][c] = best;
```

This stores the answer and returns it in one line. Any later visit to this cell takes constant time.

### Step 6: Put it together

`longestIncreasingPath` does the following:

1. Reads the grid size into `m` and `n`.
2. Creates `dp` filled with `0`.
3. Calls `dfs` from every cell, because the best path can start anywhere.
4. Keeps the largest result in `ans` and returns it.

```cpp
ans = max(ans, dfs(i, j, m, n, matrix, dp));
```

`dp` is shared by all these calls, so work done from one start is reused by the others. It is a local variable, so nothing needs to be reset between test cases.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/longest_increasing_path_in_a_matrix.cpp

---

## Complexity

**Time: `O(m * n)`**

- There are at most `200 * 200 = 40,000` states.
- Each state is computed once and checks `4` neighbours, so about `160,000` checks.
- The main loop calls `dfs` `40,000` times. Calls on solved cells return at once.

**Worst case:** every cell is still computed only once. A long increasing snake through the grid does not add work, but it does make the recursion deep.

**Space: `O(m * n)`**

- `dp` stores `40,000` integers.
- The recursion depth can reach `40,000` in the worst case.

This is easily fast enough for the constraints.

---

## Things to Remember

- **Strictly increasing** means `>`, never `>=`.
- Increasing moves cannot form a cycle, so no `visited` array is needed.
- `dp[r][c]` is the path **starting** at that cell, not ending there.
- Start `best` at `1`, because the cell itself counts.
- Check the bounds before reading `matrix[nr][nc]`.
- Try every cell as a start. The smallest value in the grid does not always begin the longest path.
- **DFS + memoization** works well when the moves form a graph with no cycles.
