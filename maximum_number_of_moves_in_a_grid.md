# Maximum Number of Moves in a Grid

LeetCode: https://leetcode.com/problems/maximum-number-of-moves-in-a-grid/

---

## Problem Statement

You get a grid of positive numbers. You start at **any cell in the first column** and keep moving to the right. Find the most moves you can make.

**Input:** `grid` is an `m x n` matrix, and `grid[i][j]` is the value at row `i`, column `j`.

**Rules:**
- From `(i, j)` you can move only to the next column, `j + 1`.
- You can move only if the next value is **strictly greater** than the current one.
- You can stop at any time. If no move is possible, the count is `0`.

| Move | Goes to |
|---|---|
| Up-right | `(i - 1, j + 1)` |
| Right | `(i, j + 1)` |
| Down-right | `(i + 1, j + 1)` |

**Examples:**

| `grid` | Output |
|---|---|
| `[[2,4,3,5],[5,4,9,3],[3,4,2,11],[10,9,13,15]]` | `3` |
| `[[3,2,4],[2,1,9],[1,1,7]]` | `0` |
| `[[1,2],[3,4]]` | `1` |
| `[[1,2,3],[1,2,3]]` | `2` |

**Constraints:**
- `2 <= m, n <= 1000`
- `4 <= m * n <= 100000`
- `1 <= grid[i][j] <= 1000000`

> Check the LeetCode page for the exact wording. This is a
> summary in my own words.

---

## How to Think

1. **This is DP on a grid.**
   We want the longest path, and many paths pass through the same cells. We should solve each cell only once.

2. **The constraints ask for about O(m * n).**
   There are at most `100000` cells. Trying every path can branch 3 ways at each column, which is far too slow.

3. **Ask one question per cell.**
   "If I stand here, how many more moves can I make?" The answer is `1 + ` the best answer among the valid next cells. If there is no valid next cell, it is `0`.

4. **Work from right to left.**
   A cell depends only on the column to its right. The last column is all `0`, so we start there.

5. **Keep only one column.**
   We never look two columns ahead. A 1D array `dp` of size `m` is enough.

6. **Watch the trap with in-place updates.**
   When we write `dp[i]`, we destroy the old value. Row `i + 1` still needs that old value for its up-right move. So we save it in `prev`.

7. **Check one example by hand** (the first one).

| Row | Col 0 | Col 1 | Col 2 | Col 3 |
|---|---|---|---|---|
| 0 | 2 | 4 | 3 | 5 |
| 1 | 5 | 4 | 9 | 3 |
| 2 | 3 | 4 | 2 | 11 |
| 3 | 10 | 9 | 13 | 15 |

| After processing | `dp` |
|---|---|
| Column 3 (start) | `[0, 0, 0, 0]` |
| Column 2 | `[1, 1, 1, 1]` |
| Column 1 | `[2, 2, 2, 2]` |
| Column 0 | `[3, 0, 3, 0]` |

The maximum is `3`. One such path is `2 -> 4 -> 9 -> 11`.

---

## How to Break the Problem

1. Set every answer for the last column to `0`.
2. Visit the other columns from right to left.
3. For each cell, check its three next cells.
4. Update `dp` without losing values that are still needed.
5. Return the largest value for the first column.

---

## How to Build the Solution

### Step 1: Create the dp array

```cpp
vector<int> dp(m, 0);
```

`dp[i]` holds the number of moves possible from row `i` of one column. At the start it describes column `n - 1`, where no move is possible. This is the **base case**.

### Step 2: Walk the columns from right to left

```cpp
for (int j = n - 2; j >= 0; j--) {
    int prev = 0;
```

We begin at `n - 2` because column `n - 1` is already done. `prev` is reset for every column, because it must never carry a value from another column.

### Step 3: Why do we need `prev`?

While we process row `i`, the array is half old and half new:

| Value needed | Where it is | Why |
|---|---|---|
| Up-right (row `i - 1`) | `prev` | `dp[i - 1]` is already overwritten |
| Right (row `i`) | `dp[i]` | Not overwritten yet |
| Down-right (row `i + 1`) | `dp[i + 1]` | Not reached yet |

### Step 4: Check the three moves

```cpp
int best = 0;
if (i > 0 && grid[i - 1][j + 1] > grid[i][j])
    best = max(best, 1 + prev);
```

`best` starts at `0`, which means "stop here". The other two checks work the same way with `dp[i]` and `dp[i + 1]`.

- `i > 0` stops us from going above the grid.
- `i + 1 < m` stops us from going below it.
- `>` is strict, so equal values are not allowed.

### Step 5: Save the old value, then write the new one

```cpp
prev = dp[i];
dp[i] = best;
```

**The order matters.** If you swap these lines, `prev` gets the new value, which belongs to column `j` and not column `j + 1`.

### Step 6: Put it together

1. Read the sizes `m` and `n`.
2. Create `dp` filled with `0`.
3. Process columns `n - 2` down to `0`.
4. For each cell, find `best` and update `prev` and `dp[i]`.
5. Return `*max_element(dp.begin(), dp.end())`, because we may start at any row.

There are no class-member variables, so nothing needs a reset between test cases.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/maximum_number_of_moves_in_a_grid.cpp

---

## Complexity

- **Time:** `O(m * n)`. There are at most `100000` cells and `3` checks per cell, so about `300000` checks.
- **Worst case:** the code has no early exit, so it visits every cell outside the last column. This is still very small.
- **Space:** `O(m)` extra, at most `1000` integers. There is no recursion.

This is easily fast enough for the constraints.

---

## Things to Remember

- You can start at any row, but only in column `0`.
- The next value must be **strictly greater**.
- Fill from right to left, since each cell depends on the next column.
- In a 1D DP, save the old `dp[i]` before you overwrite it.
- Reset `prev` to `0` for every column.
- Check row bounds before reading `i - 1` or `i + 1`.
- Count **moves**, not cells.
