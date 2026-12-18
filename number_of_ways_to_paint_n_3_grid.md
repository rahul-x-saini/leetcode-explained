# Number of Ways to Paint N × 3 Grid

LeetCode: https://leetcode.com/problems/number-of-ways-to-paint-n-3-grid/

---

## Problem Statement

We have a grid with `n` rows and exactly `3` columns. We must paint every cell with one of three colors: **Red**, **Yellow** or **Green**. We need to count how many valid ways there are to paint the whole grid. Because the count gets huge, we return it modulo `10^9 + 7`.

**Input:**
- `n` is the number of rows. The number of columns is always `3`.

**Rules:**
- Each cell gets exactly one color: Red, Yellow or Green.
- Two cells that touch each other must have different colors.
- "Touch" means sharing a side: left-right in the same row, or up-down in the same column.
- Diagonal cells can have the same color.
- Return the answer modulo `10^9 + 7`.

**Examples:**

| Input `n` | Output | Note |
|-----------|--------|------|
| 1 | 12 | Only one row, so `3 * 2 * 2` |
| 2 | 54 | Checked by hand in "How to Think" |
| 7 | 106494 | Checked by running the recurrence by hand |
| 5000 | 30228214 | Given in the problem |

**Constraints:**
- `n == grid.length`
- `1 <= n <= 5000`

> Check the LeetCode page for the exact wording. This is a
> summary in my own words.

---

## How to Think

1. **This is a counting problem, solved with DP.** We are not asked to list the grids. We only count them, so we should build the count row by row.
2. **The constraints give a hint.** `n` goes up to `5000`, so we cannot try all grids. The number of grids grows like a power of about `3.5` per row. We need a loop of about `n` steps.
3. **Key observation: a row has only two shapes.** A valid row of 3 cells is either:
   - **ABA**: first and third cell have the same color, the middle one is different (like Red, Yellow, Red).
   - **ABC**: all three cells have different colors (like Red, Yellow, Green).

   The next row depends only on the shape of the current row, not on the exact colors. By symmetry, every ABA row behaves the same way, and every ABC row behaves the same way.
4. **Count the starting rows.**
   - ABA: pick `A` in 3 ways, then `B` in 2 ways. That is `3 * 2 = 6`.
   - ABC: pick the colors in order, `3 * 2 * 1 = 6`.
   - Total for `n = 1` is `6 + 6 = 12`.
5. **Count the transitions.** Take an ABA row like `R Y R`. The row below must have a first cell not `R`, a middle cell not `Y`, and a third cell not `R`. Listing all valid rows gives 5:
   - `Y R Y`, `Y G Y`, `G R G` are ABA (3 rows).
   - `Y R G`, `G R Y` are ABC (2 rows).

   Now take an ABC row like `R Y G`. The valid rows below are 4:
   - `Y R Y`, `Y G Y` are ABA (2 rows).
   - `Y G R`, `G R Y` are ABC (2 rows).

   So the transition table is:

   | Row above | Next ABA | Next ABC |
   |-----------|----------|----------|
   | ABA | 3 | 2 |
   | ABC | 2 | 2 |

6. **Hidden trap: do not forget the mod.** The numbers grow fast. With `n = 5000` they cannot fit in a normal integer, so we take the mod at every step.
7. **Worked check for `n = 2`.**
   - Start: `ABA = 6`, `ABC = 6`.
   - Next ABA = `6 * 3 + 6 * 2 = 18 + 12 = 30`.
   - Next ABC = `6 * 2 + 6 * 2 = 12 + 12 = 24`.
   - Total = `30 + 24 = 54`. This matches the expected output.

Once we see that only the shape matters, the problem becomes two numbers that update in a loop.

---

## How to Break the Problem

1. Define the two row shapes: `ABA` and `ABC`.
2. Set the counts for the first row: 6 and 6.
3. Find how many rows of each shape can follow each shape (the transition table).
4. Loop from row 2 to row `n`, updating both counts using the table.
5. Keep every number under the mod.
6. Return the sum of both counts.

---

## How to Build the Solution

### Step 1: Set the modulus

We need the answer modulo `10^9 + 7`, so we store it as a constant.

```cpp
const int MOD = 1e9 + 7;
```

We also use `using ll = long long;` at the top. The values we multiply can be close to `10^9`, and multiplying by 3 pushes them past the range of `int`. So the counts are stored as `ll`.

### Step 2: Start with row 1

For the first row, both shapes have 6 ways.

```cpp
ll ABA = 6;
ll ABC = 6;
```

- `ABA` = number of ways to paint the grid so far with the last row being ABA shape.
- `ABC` = same, with the last row being ABC shape.

If `n == 1`, the loop below does not run, and we return `6 + 6 = 12`. So the base case is handled without any special `if`.

### Step 3: Loop over the remaining rows

We already painted row 1, so we add rows `2` to `n`.

```cpp
for(int i = 2; i <= n; i++){
    ...
}
```

Each loop run adds one more row to the grid.

### Step 4: Compute the next counts from the transition table

This is the main idea. Each old ABA grid can be extended by 3 ABA rows or 2 ABC rows. Each old ABC grid can be extended by 2 ABA rows or 2 ABC rows.

```cpp
ll NextABA = (ABA * 3 + ABC * 2) % MOD;
ll NextABC = (ABA * 2 + ABC * 2) % MOD;
```

**Why do we use `NextABA` and `NextABC` as new variables?** `NextABC` needs the old value of `ABA`. If we updated `ABA` first, `NextABC` would use the wrong number. So we compute both new values first, then copy them over.

**Why `% MOD` here?** The numbers grow very fast. Taking the mod in every step keeps them small. Since `ABA` and `ABC` are both below `MOD` (about `10^9`), the expression `ABA * 3 + ABC * 2` is at most about `5 * 10^9`, which fits safely in `long long`.

### Step 4b: Move to the next row

```cpp
ABA = NextABA;
ABC = NextABC;
```

Now `ABA` and `ABC` describe the grid that has one more row. The old values are not needed anymore, so we only keep two numbers in memory.

### Step 5: Return the total

The last row is either ABA or ABC, and nothing else. So the answer is the sum of both.

```cpp
return (ABA + ABC) % MOD;
```

The final `% MOD` is needed because the sum of two values below `MOD` can be above `MOD`.

### Step 6: Put it together

The main function `numOfWays(int n)` does this:

1. Set `MOD = 1e9 + 7`.
2. Set `ABA = 6` and `ABC = 6` for the first row.
3. For each row from `2` to `n`, compute `NextABA` and `NextABC` from the transition table, with mod.
4. Copy the new values into `ABA` and `ABC`.
5. Return `(ABA + ABC) % MOD`.

There is no recursion and no class-member variable, so there is nothing to reset between test cases. All variables are local.

**Check with `n = 7`** (running the loop by hand):

| Row | ABA | ABC | Total |
|-----|-----|-----|-------|
| 1 | 6 | 6 | 12 |
| 2 | 30 | 24 | 54 |
| 3 | 138 | 108 | 246 |
| 4 | 630 | 492 | 1122 |
| 5 | 2874 | 2244 | 5118 |
| 6 | 13110 | 10236 | 23346 |
| 7 | 59802 | 46692 | 106494 |

The last total is `106494`, which matches the expected output.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/number_of_ways_to_paint_n_3_grid.cpp

---

## Complexity

- **Time complexity:** `O(n)`. The loop runs `n - 1` times, and each run does a fixed number of multiplications, additions and mod operations. For `n = 5000`, that is about `4999` loop runs.
- **Worst case:** `n = 5000`. The work is still tiny, because each loop run costs only a few operations. The real runtime is far below one millisecond. There is no pruning needed, since we never build the grids.
- **Space complexity:** `O(1)`. We only keep `ABA`, `ABC`, `NextABA`, `NextABC` and `MOD`. There is no recursion and no dp array.
- This is fast enough for the constraints.

**Note on the code:** The solution is correct, and I found nothing wrong in it. It is already `O(1)` in space. If `n` were as big as `10^18`, we could write the same transition as a `2 x 2` matrix and use fast matrix power for `O(log n)` time. For `n <= 5000` this is not needed, and the simple loop is the better choice.

---

## Things to Remember

- **Only the shape of a row matters**, not its exact colors. ABA and ABC are enough.
- **Start with 6 and 6**, not 12 in one variable. The two shapes have different transitions.
- **Transitions:** ABA gives 3 ABA and 2 ABC. ABC gives 2 ABA and 2 ABC. Keep this table in mind.
- **Use temporary variables** (`NextABA`, `NextABC`) so the old value is not overwritten too early.
- **Use `long long` and take `% MOD` every step**, so nothing overflows.
- **`n = 1` works without a special case**, because the loop starts at `2` and does not run.
- **Add both counts at the end** and take the mod once more.
