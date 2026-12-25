# Minimum Falling Path Sum II

LeetCode: https://leetcode.com/problems/minimum-falling-path-sum-ii/

---

## Problem Statement

You get a square `grid` of integers with `n` rows and `n` columns. You walk from the top row to the bottom row, picking **one number from each row**. Find the smallest possible total.

**Inputs**
- `grid[i][j]` is the number in row `i`, column `j`.

**Rules**
- Pick exactly one number from every row.
- Two numbers picked in **neighbouring rows** cannot be in the **same column**.
- You may jump to any other column, not only an adjacent one.
- Return the minimum sum of the picked numbers.

**Examples**

| `grid` | Output | One best path |
|---|---|---|
| `[[1,2,3],[4,5,6],[7,8,9]]` | `13` | 1 → 5 → 7 |
| `[[2,1,3],[6,5,4],[7,8,9]]` | `12` | 1 → 4 → 7 |
| `[[-2,-18],[-3,-4]]` | `-21` | -18 → -3 |
| `[[7]]` | `7` | 7 |

**Constraints**
- `n == grid.length == grid[i].length`
- `1 <= n <= 200`
- `-99 <= grid[i][j] <= 99`

> Check the LeetCode page for the exact wording. This is a summary in my own words.

---

## How to Think

1. **This is a row-by-row DP.** The best total ending at a cell depends only on the best totals of the previous row.

2. **The simple DP is O(n³).** For each cell, you check all `n` columns above it except its own. With `n = 200`, that is about 8 million checks. It passes, but we can do better.

3. **Key observation: you only need the two smallest totals from the previous row.** Every cell wants the smallest one. Only the cell in the same column as that smallest total cannot use it. That cell takes the second smallest.

4. **So remember three things per row.** The smallest total (`firstMin`), its column (`firstIndex`), and the second smallest total (`secondMin`).

5. **Trap: duplicate minimums.** If the smallest value appears twice, `secondMin` must equal `firstMin`. Then the blocked column still gets the same small value from the other column.

6. **Trap: greedy fails.** Taking the smallest number in each row, or locking in one choice early, can force a bad pick later. We keep totals for every column and reduce them to the best two.

7. **Hand check** with `[[2,1,3],[6,5,4],[7,8,9]]`:

| Row | Totals per column | `firstMin` | `firstIndex` | `secondMin` |
|---|---|---|---|---|
| 0 | `2, 1, 3` | 1 | 1 | 2 |
| 1 | `6+1=7, 5+2=7, 4+1=5` | 5 | 2 | 7 |
| 2 | `7+5=12, 8+5=13, 9+7=16` | 12 | 0 | 13 |

The answer is `12`. In row 1, column 1 had to use `secondMin` because `firstMin` came from column 1.

---

## How to Break the Problem

1. Find the two smallest values in the first row, and the column of the smallest.
2. For every next row, add the correct previous minimum to each cell.
3. While doing that, find the two smallest new totals.
4. Replace the old three values with the new ones.
5. Return the smallest total after the last row.

---

## How to Build the Solution

### Step 1: Set up the three trackers

```cpp
int firstMin = INT_MAX;
int secondMin = INT_MAX;
int firstIndex = -1;
```

`INT_MAX` means "nothing found yet", so any real value will replace it. `firstIndex = -1` means no column is chosen yet.

### Step 2: Process the first row

The first row has nothing above it, so each total is just the cell value.

```cpp
if(grid[0][j] < firstMin){
    secondMin = firstMin;
    firstMin = grid[0][j];
    firstIndex = j;
}
else if(grid[0][j] < secondMin){
    secondMin = grid[0][j];
}
```

**Order matters.** Move the old `firstMin` down to `secondMin` before overwriting it.

A value equal to `firstMin` fails the first check and passes the second. This is how duplicates are handled.

### Step 3: Start fresh trackers for each new row

```cpp
int newFirst = INT_MAX;
int newSecond = INT_MAX;
int newFirstIndex = -1;
```

**Why do we need new variables?** Every cell in the current row must read the **previous** row's minimums. Updating `firstMin` in the middle of a row would mix the two rows and break the answer.

### Step 4: Compute each cell's best total

```cpp
int val = grid[i][j];
if(j == firstIndex) val += secondMin;
else val += firstMin;
```

This is the whole DP transition. If the cell is under the previous minimum, it takes the second minimum. Every other cell takes the first.

### Step 4b: Keep the two smallest new totals

`val` goes through the same two-minimum update as in Step 2, using `newFirst`, `newSecond` and `newFirstIndex`.

### Step 5: Move to the next row

```cpp
firstMin = newFirst;
secondMin = newSecond;
firstIndex = newFirstIndex;
```

The current row now becomes the previous row. No DP array is needed.

### Put it together

1. Read `n` from the grid size.
2. Scan row 0 to fill `firstMin`, `secondMin` and `firstIndex`.
3. For rows `1` to `n - 1`, compute each `val` and track the new two minimums.
4. Copy the new values over the old ones after each row.
5. Return `firstMin`.

**Edge case `n = 1`:** `secondMin` stays `INT_MAX`, but the row loop never runs, so it is never added to anything. For `n >= 2`, the first row always sets a real `secondMin`, so there is no overflow.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/minimum_falling_path_sum_ii.cpp

---

## Complexity

- **Time: O(n²).** Each cell is visited once. With `n = 200`, that is `200 × 200 = 40,000` cells.
- **Worst case:** the same 40,000 visits. There is no pruning or early exit, and each visit is constant work.
- **Space: O(1)** extra. Only a few integers are stored, and `grid` is not changed.

This is easily fast enough for the constraints.

---

## Things to Remember

- Only the **two smallest** totals of the previous row matter.
- Store the **column** of the smallest total, not only its value.
- Duplicate minimums must give `secondMin == firstMin`.
- When a new minimum appears, shift the old one to second **first**.
- Never update the old minimums while a row is still being processed.
- Never add `INT_MAX` to a value. Check that `n = 1` avoids it.
- Values can be negative, so do not start a minimum at `0`.
