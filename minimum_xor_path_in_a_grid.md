# Minimum XOR Path in a Grid

LeetCode: https://leetcode.com/problems/minimum-xor-path-in-a-grid/

---

## Problem Statement

You have a grid of numbers. You walk from the top-left cell to the bottom-right cell. You XOR together every number you step on. Find the smallest XOR value you can finish with.

**Input**

- `grid`: an `m x n` array of integers. `grid[i][j]` is the value in row `i`, column `j`.

**Rules**

- Start at `(0, 0)` and end at `(m - 1, n - 1)`.
- From any cell, you can move only **right** or **down**.
- The cost of a path is the **XOR** of all its values, including the start and end cells.
- Return the minimum cost over all paths.

**Examples**

| `grid` | Output | Why |
|---|---|---|
| `[[1,2],[3,4]]` | `6` | Paths give `7` and `6` |
| `[[6,7],[5,8]]` | `9` | Paths give `9` and `11` |
| `[[2,7,5]]` | `0` | Only one path: `2 ^ 7 ^ 5 = 0` |
| `[[5]]` | `5` | Start and end are the same cell |

**Constraints**

- `1 <= m, n <= 1000`
- `m * n <= 1000`
- `0 <= grid[i][j] <= 1023`

> Check the LeetCode page for the exact wording. This is a
> summary in my own words.

---

## How to Think

1. **This is a grid DP problem.**
   You move only right or down. So every cell is reached from the cell above or the cell on the left.

2. **The normal "keep the minimum" DP fails here.**
   XOR does not keep order. A smaller value now can become a bigger value after the next XOR.

3. **The values are small.**
   Every number is at most `1023`, which fits in 10 bits. XOR of such numbers also fits in 10 bits. So a path XOR is always in `0..1023`.

4. **So store every possible XOR, not just the best one.**
   For each cell, remember which of the `1024` values can be reached. Each one is a simple yes or no.

5. **The constraints make this cheap.**
   `m * n <= 1000` and there are `1024` values. That is about one million checks.

6. **One row of memory is enough.**
   A cell only needs the cell above and the cell on the left. One array of size `n` can hold both.

7. **Check by hand:** `grid = [[1,2],[3,3]]`

| Path | XOR before last cell | Final XOR |
|---|---|---|
| Right, then down | `1 ^ 2 = 3` | `3 ^ 3 = 0` |
| Down, then right | `1 ^ 3 = 2` | `2 ^ 3 = 1` |

Before the last cell, `2` is smaller than `3`. But the answer `0` comes from `3`. If we had kept only the minimum, we would have returned `1`, which is wrong.

---

## How to Break the Problem

1. Make a set of reachable XOR values for each column.
2. Set up the start cell.
3. For every other cell, combine the sets from above and from the left.
4. XOR every value in that combined set with the current cell.
5. At the last cell, return the smallest reachable value.

---

## How to Build the Solution

### Step 1: Set up the DP

`K = 1024` is the number of possible XOR values. `dp[j]` is a `bitset` for column `j`.

```cpp
const int K = 1024;
vector<bitset<K>> dp(n);
```

`dp[j][x] = true` means: **some path to the current cell in column `j` has XOR equal to `x`.**

### Why do we need a bitset?

We only need yes or no for each value. A `bitset` uses one bit per value. It also lets us merge two sets with a single `|=`.

### Step 2: Handle the start cell

```cpp
if(i == 0 && j == 0){
    dp[0][grid[0][0]] = true;
    continue;
}
```

The only path to `(0, 0)` is the cell itself. This is the **base case**. We `continue` because this cell has no cell above or on the left.

### Step 3: Collect values from above and left

```cpp
bitset<K> from = dp[j];
if(j > 0) from |= dp[j - 1];
```

This is the key trick of the 1D array. At this moment:

- `dp[j]` is **not yet updated** for row `i`, so it still holds the cell **above**.
- `dp[j - 1]` is **already updated** for row `i`, so it holds the cell on the **left**.

The `j > 0` check stops us from reading outside the array.

In the first row there is nothing above. That is fine, because `dp[j]` is still empty there and adds nothing.

### Step 4: Apply the current cell

```cpp
dp[j].reset();
for(int x = 0; x < K; x++){
    if(from[x]) dp[j][x ^ grid[i][j]] = true;
}
```

Every value that could arrive here gets XORed with `grid[i][j]`.

**Why `reset()`?** `dp[j]` still holds the values of the cell above. Those paths have not included the current cell. If we did not clear them, they would stay as fake results.

**Why copy into `from` first?** We clear `dp[j]` and then write into it. We need the old values saved somewhere else.

For `[[1,2],[3,3]]`, the sets look like this:

| Cell | Arriving values (`from`) | New `dp[j]` |
|---|---|---|
| `(0,0)` | base case | `{1}` |
| `(0,1)` | `{1}` | `{3}` |
| `(1,0)` | `{1}` | `{2}` |
| `(1,1)` | `{3, 2}` | `{0, 1}` |

### Step 5: Find the smallest reachable value

```cpp
for(int x = 0; x < K; x++){
    if(dp[n - 1][x]) return x;
}
```

After the last row, `dp[n - 1]` belongs to the bottom-right cell. We scan from `0` upward, so the **first value found is the minimum**.

### Put it together

1. Read `m` and `n`, and create `dp` with `n` empty bitsets.
2. Walk the grid row by row, left to right.
3. Set the start cell, or merge and XOR for every other cell.
4. Return the first set value in `dp[n - 1]`.

The `return -1` at the end is never reached. There is always at least one path. It is there so the function returns something on every code path.

There are no class-member variables, so nothing needs to be reset between test cases.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/minimum_xor_path_in_a_grid.cpp

---

## Complexity

**Time:** `O(m * n * K)`

- At most `1000` cells.
- Each cell loops over `1024` values.
- That is about `1,024,000` iterations.
- The bitset copy, merge and reset work on whole machine words, so they add very little.

There is no pruning. Every cell except the start always runs the full loop over `K`.

**Space:** `O(n * K)` bits

- `n` bitsets of `1024` bits each.
- In the worst case (`n = 1000`), that is about 128 KB.
- There is no recursion, so no extra stack depth.

This is easily fast enough for the constraints.

---

## Things to Remember

- **Do not keep only the minimum XOR.** A larger value now can give a smaller result later.
- **Small value limits are a hint.** Values up to `1023` mean you can track all `1024` XOR results.
- **In the 1D array, `dp[j]` is above and `dp[j - 1]` is left.** This is true only when `j` goes left to right.
- **Save the old set before `reset()`.** Otherwise the incoming values are lost.
- **Handle the start cell separately.** Without it, every set stays empty.
- **The answer is the first set bit.** Scan from `0` upward and return at once.
