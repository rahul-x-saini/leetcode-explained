# Minimum Falling Path Sum

LeetCode: https://leetcode.com/problems/minimum-falling-path-sum/

---

## Problem Statement

You get a square grid of numbers. A **falling path** starts at any cell in the top row and moves down one row at a time until it reaches the bottom row. Find the smallest possible sum of the cells on such a path.

**Input:**
- `matrix`: an `n x n` grid of integers. `matrix[i][j]` is the value at row `i`, column `j`.

**Rules:**
- Start at **any** column of the first row.
- From `(i, j)` you can move only to the next row.
- You may end at **any** column of the last row.
- You must stay inside the grid.

| Move from `(i, j)` | Lands on | Allowed when |
|---|---|---|
| Down-left | `(i+1, j-1)` | `j > 0` |
| Straight down | `(i+1, j)` | always |
| Down-right | `(i+1, j+1)` | `j < n-1` |

**Examples:**

| `matrix` | Output |
|---|---|
| `[[2,1,3],[6,5,4],[7,8,9]]` | `13` |
| `[[-19,57],[-40,-5]]` | `-59` |
| `[[1,2,3],[4,5,6],[7,8,9]]` | `12` |
| `[[5]]` | `5` |

**Constraints:**
- `n == matrix.length == matrix[i].length`
- `1 <= n <= 100`
- `-100 <= matrix[i][j] <= 100`

> Check the LeetCode page for the exact wording. This is a summary in my own words.

---

## How to Think

1. **This is a DP on a grid.**
   We want a minimum over many paths, and different paths pass through the same cells. Shared work means we can save answers.

2. **Brute force is far too slow.**
   There are `n` starting cells and up to 3 moves per row. That is up to about `n * 3^(n-1)` paths, which is hopeless for `n = 100`. An `O(n^2)` solution is easy to afford.

3. **Key observation: look backwards.**
   To reach `(i, j)`, you must come from `(i-1, j-1)`, `(i-1, j)` or `(i-1, j+1)`. So the best sum ending at `(i, j)` is its own value plus the smallest of those three best sums.

4. **Greedy is a trap.**
   Take `[[1,2,9],[8,8,3],[5,5,5]]`. Greedy starts at `1`, is forced to take `8`, then takes `5`, giving `14`. The path `2 -> 3 -> 5` gives `10`.

5. **Only the previous row matters.**
   Row `i` needs only row `i-1`. We do not need a full 2D table.

6. **Hand check.** Take `[[2,1,3],[6,5,4],[7,8,9]]`.

   Start with the first row: `dp = [2, 1, 3]`.

   Row 1:
   - `6 + min(2, 1) = 7`
   - `5 + min(2, 1, 3) = 6`
   - `4 + min(1, 3) = 5`

   Row 2, using `dp = [7, 6, 5]`:
   - `7 + min(7, 6) = 13`
   - `8 + min(7, 6, 5) = 13`
   - `9 + min(6, 5) = 14`

   The smallest value in `[13, 13, 14]` is **13**.

---

## How to Break the Problem

1. Set up the best sums for the first row.
2. Visit the remaining rows from top to bottom.
3. For each cell, find the smallest best sum among its valid parents.
4. Add the cell's value to it.
5. Make the new row the previous row.
6. Return the smallest value in the final row.

---

## How to Build the Solution

### Step 1: Start with the first row

`dp[j]` means **the smallest falling path sum that ends at column `j` of the last processed row**.

For the first row, a path is just the cell itself. So `dp` is a copy of that row. This is the base case.

```cpp
vector<int> dp(matrix[0].begin(), matrix[0].end());
```

### Why do we need `dp` and `curr`?

Each new cell reads three values from the row above: `dp[j-1]`, `dp[j]` and `dp[j+1]`.

If we wrote new values straight into `dp`, then `dp[j-1]` would already belong to the current row. The answer could be wrong. So new values go into a separate array, `curr`.

### Step 2: Go row by row

```cpp
for(int i = 1; i < n; i++){
    vector<int> curr(n);
```

The loop starts at `i = 1` because row `0` is already inside `dp`. If `n = 1`, the loop does not run at all.

### Step 3: Pick the best parent

The cell directly above always exists, so it is the first guess.

```cpp
int mini = dp[j];

if(j > 0) mini = min(mini, dp[j-1]);
if(j < n-1) mini = min(mini, dp[j+1]);
```

The two `if` checks protect the edges:
- The leftmost column has no up-left parent.
- The rightmost column has no up-right parent.

### Step 4: Extend the path

```cpp
curr[j] = matrix[i][j] + mini;
```

Every path ending here must pass through one of the parents. We keep only the cheapest one.

### Step 4b: Move to the next row

```cpp
dp = curr;
```

This runs after the whole row is filled, not inside the column loop. Now `dp` describes row `i`.

### Step 5: Put it together

1. Copy the first row into `dp`.
2. For every later row, build `curr` using only `dp` and that row.
3. Replace `dp` with `curr`.
4. Return the minimum of `dp`, because the path may end at any column.

```cpp
return *min_element(dp.begin(), dp.end());
```

`min_element` returns an iterator, so `*` is needed to get the value.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/minimum_falling_path_sum.cpp

---

## Complexity

**Time: `O(n^2)`**
- The outer loop runs `n - 1` times and the inner loop runs `n` times.
- For `n = 100`, that is `99 * 100 = 9,900` cell updates.
- Each update compares at most 3 parents.
- The final minimum scans 100 values.

There is no pruning or early exit. Every cell is processed, so the work depends only on `n`, not on the values.

**Space: `O(n)`**
- Only two rows, `dp` and `curr`, are alive at a time.
- There is no recursion.

This is easily fast enough for `n <= 100`.

---

## Things to Remember

- `dp[j]` is the best sum **ending** at column `j`, not the value of one cell.
- The first row is the base case, so start the loop at row `1`.
- Check `j > 0` and `j < n-1` before reading diagonal parents.
- Do not overwrite `dp` while the current row still needs it.
- The answer is the minimum of the last row, not `dp[0]` or `dp[n-1]`.
- Values can be negative, so never start a minimum at `0`.
- Picking the cheapest next cell greedily can miss the best path.

---

## Notes on the Code

The solution is correct and needs no change in approach. One small point: `dp = curr;` copies `n` values for every row. `dp.swap(curr);` would avoid the copy. The time complexity stays the same.
