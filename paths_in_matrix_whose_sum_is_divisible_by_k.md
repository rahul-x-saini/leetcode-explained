# Paths In Matrix Whose Sum Is Divisible By K

LeetCode: https://leetcode.com/problems/paths-in-matrix-whose-sum-is-divisible-by-k/

---

## Problem Statement

You get an `m x n` grid of numbers and an integer `k`. You start at the top-left cell and want to reach the bottom-right cell. Count the paths whose total sum can be divided by `k`.

**Inputs**
- `grid`: the matrix. `grid[i][j]` is the value in row `i`, column `j`.
- `k`: the number the path sum must be divisible by.

**Rules**
- You can move only **right** or **down**.
- The path sum includes the start cell and the end cell.
- A path counts only if `sum % k == 0`.
- The answer can be huge, so return it modulo `1e9 + 7`.

**Examples**

| `grid` | `k` | Output |
|---|---|---|
| `[[5,2,4],[3,0,5],[0,7,2]]` | 3 | 2 |
| `[[0,0]]` | 5 | 1 |
| `[[7,3,4,9],[2,3,6,2],[2,3,7,0]]` | 1 | 10 |

**Constraints**
- `1 <= m, n <= 5 * 10^4`
- `1 <= m * n <= 5 * 10^4`
- `0 <= grid[i][j] <= 100`
- `1 <= k <= 50`

> Check the LeetCode page for the exact wording. This is a
> summary in my own words.

---

## How to Think

1. **This is a counting problem on a grid.**
   We count paths, and moves go only right or down. That points to DP.

2. **Brute force is too slow.**
   The number of paths grows exponentially. A grid of `200 x 200` is allowed, and it has far too many paths to try one by one.

3. **`k` is small.**
   `k` is at most 50. This is a strong hint to keep the remainder as part of the DP state.

4. **Only the remainder matters.**
   We do not need the real sum of a path. Two paths with the same `sum % k` behave the same from here on.

5. **Watch the subtraction.**
   In C++, `%` can give a negative result for a negative number. We add `k` before taking `% k`.

6. **Check one example by hand.**
   Take the first example with `k = 3`. There are 6 paths. Two of them work:
   - Right, Right, Down, Down: `5 + 2 + 4 + 5 + 2 = 18`, and `18 % 3 = 0`
   - Down, Right, Right, Down: `5 + 3 + 0 + 5 + 2 = 15`, and `15 % 3 = 0`

   The other four sums are 14, 16, 17 and 17. So the answer is **2**.

---

## How to Break the Problem

1. Define a state: cell `(i, j)` and remainder `r`.
2. Set the starting state at cell `(0, 0)`.
3. Visit cells row by row.
4. For each remainder, find which old remainder leads to it.
5. Add the counts from the top cell and the left cell.
6. Return the count at the last cell with remainder `0`.

---

## How to Build the Solution

### Step 1: Read the sizes and set the modulus

```cpp
int m = grid.size();
int n = grid[0].size();
int mod = 1e9 + 7;
```

`m` is the number of rows and `n` is the number of columns.

### Step 2: Create the DP table

```cpp
vector<vector<vector<int>>> dp(m, vector<vector<int>>(n, vector<int>(k, 0)));
```

`dp[i][j][r]` means: **the number of paths from the start to `(i, j)` whose sum has remainder `r`.**

### Step 2b: Why do we need the third dimension?

A single count per cell loses information. We would know how many paths reach a cell, but not which of them can still end with a sum divisible by `k`. The index `r` keeps them in `k` separate groups.

### Step 3: Set the base case

```cpp
dp[0][0][grid[0][0] % k] = 1;
```

There is exactly one path to the start cell. Its sum is `grid[0][0]`.

### Step 4: Visit every cell

```cpp
for (int i = 0; i < m; i++) {
    for (int j = 0; j < n; j++) {
        if (i == 0 && j == 0) continue;
```

Row by row order makes sure the top and left cells are ready before the current cell. We use `continue` to skip only the start cell, which is already filled. A `break` would stop the whole first row.

### Step 5: Find the previous remainder

```cpp
for (int r = 0; r < k; r++) {
    int prev = (r - grid[i][j] % k + k) % k;
```

We want paths that have remainder `r` **after** adding this cell. So before this cell, the remainder must have been `prev`:

`(prev + grid[i][j]) % k == r`

The `+ k` keeps the value non-negative. For example, with `r = 0`, `grid[i][j] = 5` and `k = 3`:

`prev = (0 - 2 + 3) % 3 = 1`

This is correct, because `(1 + 5) % 3 = 0`.

### Step 6: Add paths from the top and the left

```cpp
if (i > 0) {
    dp[i][j][r] = (dp[i][j][r] + dp[i-1][j][prev]) % mod;
}
if (j > 0) {
    dp[i][j][r] = (dp[i][j][r] + dp[i][j-1][prev]) % mod;
}
```

- A path enters `(i, j)` from the top or from the left, never both. So adding them counts each path once.
- `i > 0` and `j > 0` stop us from reading outside the grid.
- Both values are below `mod`, so their sum still fits in an `int`.

### Step 6b: The table for the first example

Each cell shows the counts for remainders `[0, 1, 2]`.

| | `j = 0` | `j = 1` | `j = 2` |
|---|---|---|---|
| `i = 0` | `[0,0,1]` | `[0,1,0]` | `[0,0,1]` |
| `i = 1` | `[0,0,1]` | `[0,1,1]` | `[1,2,0]` |
| `i = 2` | `[0,0,1]` | `[2,0,1]` | `[2,1,3]` |

The last cell holds `2 + 1 + 3 = 6` paths, which is every path. Only the 2 paths with remainder `0` count.

### Step 7: Put it together

1. Read `m`, `n` and set `mod`.
2. Build `dp` with all zeros. It is a local variable, so there is nothing to reset between test cases.
3. Set the start state.
4. Fill the table with three loops: `i`, `j`, `r`.
5. Return `dp[m-1][n-1][0]`.

```cpp
return dp[m-1][n-1][0];
```

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/paths_in_matrix_whose_sum_is_divisible_by_k.cpp

---

## Complexity

**Time: `O(m * n * k)`**
- `m * n` is at most `5 * 10^4` cells.
- `k` is at most `50`.
- That is at most `2.5 * 10^6` states.
- Each state does at most 2 additions, so about `5 * 10^6` in total.

The worst case is `m * n = 50000` with `k = 50`. There is no pruning or early exit, so every state is visited. Cells on the first row or column do only one addition.

**Space: `O(m * n * k)`**
- The table holds at most `2.5 * 10^6` integers, about 10 MB plus vector overhead.
- There is no recursion.

This is fast enough for the constraints.

---

## Things to Remember

- When a sum must be divisible by a small `k`, keep the **remainder** in the state.
- Use `(r - value % k + k) % k` to avoid a negative remainder.
- Set the start cell first, then skip it with `continue`.
- Check `i > 0` and `j > 0` before reading the top or left cell.
- Apply `% mod` after every addition.
- The answer is at remainder `0`, not the total of all remainders.

---

## A Note on Memory Use

The code is correct, but it stores more than it needs. Each row depends only on the row above and the current row. You could keep just those rows and reduce space to `O(n * k)`. The time stays the same.
