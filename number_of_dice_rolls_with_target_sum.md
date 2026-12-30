# Number of Dice Rolls With Target Sum

LeetCode: https://leetcode.com/problems/number-of-dice-rolls-with-target-sum/

---

## Problem Statement

You have `n` dice. Each die has `k` faces, numbered from `1` to `k`. You roll all of them. Count the number of ways the face values can add up to `target`.

**Inputs**

- `n`: the number of dice.
- `k`: the number of faces on each die.
- `target`: the sum we want.

**Rules**

- Every die must be rolled.
- Each die shows exactly one value from `1` to `k`.
- Dice are treated as separate. `1 + 6` and `6 + 1` are two different ways.
- The answer can be huge, so return it modulo `10^9 + 7`.

**Examples**

| `n` | `k` | `target` | Output | Why |
|-----|-----|----------|--------|-----|
| 1 | 6 | 3 | 1 | Only the face `3` works |
| 2 | 6 | 7 | 6 | `1+6`, `2+5`, `3+4`, `4+3`, `5+2`, `6+1` |
| 2 | 6 | 13 | 0 | The largest possible sum is `12` |
| 30 | 30 | 500 | 222616187 | Huge count, shown modulo `10^9 + 7` |

**Constraints**

- `1 <= n, k <= 30`
- `1 <= target <= 1000`

> Check the LeetCode page for the exact wording. This is a summary in my own words.

---

## How to Think

1. **This is a counting problem.**
   We are not asked for one valid roll. We are asked how many there are. Counting with repeated sub-problems points to DP.

2. **Brute force is too slow.**
   There are `k^n` possible rolls. In the worst case that is `30^30`. We cannot try them one by one.

3. **Look at the last die.**
   Say the last die shows `face`. Then the other dice must add up to `t - face`. So the ways for `t` are the sum of the ways for every possible `t - face`.

4. **Only two rows are needed.**
   The answer for `i` dice depends only on the answer for `i - 1` dice. Older rows can be thrown away.

5. **Some sums are impossible.**
   With `i` dice, the smallest sum is `i` and the largest is `i * k`. We can skip everything outside that range.

6. **Check one example by hand.**
   Take `n = 3`, `k = 3`, `target = 6`. Each cell is the number of ways to get that sum.

| Dice | sum 1 | sum 2 | sum 3 | sum 4 | sum 5 | sum 6 |
|------|-------|-------|-------|-------|-------|-------|
| 1 | 1 | 1 | 1 | 0 | 0 | 0 |
| 2 | 0 | 1 | 2 | 3 | 2 | 1 |
| 3 | 0 | 0 | 1 | 3 | 6 | **7** |

For 3 dice and sum `6`, the last die can be `1`, `2` or `3`. The first two dice must then make `5`, `4` or `3`. From the row above, that is `2 + 3 + 2 = 7`.

---

## How to Break the Problem

1. Set up the answer for zero dice.
2. Add the dice one at a time.
3. For each number of dice, find the range of sums that are possible.
4. For each sum, add up the ways over every value of the last die.
5. Replace the old row with the new row.
6. Return the value at `target`.

---

## How to Build the Solution

### Step 1: Set up the base case

`dp[t]` is the number of ways to get sum `t` using the dice processed so far.

```cpp
vector<int> dp(target + 1, 0);
dp[0] = 1;
```

Before any die is rolled, there is **exactly one way** to make sum `0`: do nothing. No other sum is possible. Every later count is built from this single `1`.

### Step 2: Add one die at a time

```cpp
for(int i = 1; i <= n; i++){
    vector<int> curr(target + 1, 0);
```

`curr` is the row for `i` dice. It is built only from `dp`, the row for `i - 1` dice.

### Step 2b: Why do we need a separate `curr`?

If we wrote into `dp` directly while looping `t` upward, `dp[t - face]` could already hold a value for `i` dice. The same die would then be used more than once. A fresh `curr` keeps the two rows apart.

It also starts at all zeros, so impossible sums stay `0`.

### Step 3: Loop over only the possible sums

```cpp
for(int t = i; t <= min(target, i * k); t++){
```

- `t` starts at `i`, because `i` dice add up to at least `i`.
- `t` stops at `i * k`, because that is the most `i` dice can make.
- `min()` also stops at `target`, because larger sums are never needed.

### Step 4: Try every value of the last die

```cpp
for(int face = 1; face <= min(k, t - i + 1); face++){
```

`face` is the value shown by die number `i`. It cannot be more than `k`.

It also cannot be more than `t - i + 1`. The other `i - 1` dice need a sum of at least `i - 1`, so:

`t - face >= i - 1`, which gives `face <= t - i + 1`

For example, with `i = 3` and `t = 4`, `face` can only be `1` or `2`. A `3` would leave just `1` for two dice.

This limit also keeps the index `t - face` from going below zero.

### Step 5: Count the ways

```cpp
curr[t] = (curr[t] + dp[t - face]) % mod;
```

Each way of making `t - face` with `i - 1` dice becomes one way of making `t`, by adding this `face`.

We take `% mod` after **every addition**. Both values are below `10^9 + 7`, so their sum still fits in an `int`.

### Step 6: Move to the next row

```cpp
dp = curr;
```

The row for `i` dice becomes the "previous" row for die `i + 1`.

### Put it together

1. Set `mod` to `10^9 + 7`.
2. Create `dp` with `dp[0] = 1`.
3. For each die from `1` to `n`, build `curr` from `dp`.
4. Copy `curr` into `dp`.
5. Return `dp[target]`.

If `target < n` or `target > n * k`, the final row never fills that position, so the function returns `0` without any special check.

All variables are local to `numRollsToTarget`, so nothing has to be reset between test cases.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/number_of_dice_rolls_with_target_sum.cpp

---

## Complexity

- **Time:** `O(n * target * k)`. The simple upper bound is `30 * 1000 * 30 = 900,000` steps.
- **Worst case in practice:** the sum is also limited by `i * k`, so it never goes past `900`. With the limit on `face`, the inner line runs about `392,000` times when `n = 30`, `k = 30` and `target >= 900`.
- **Space:** `O(target)`. Only two rows of size `target + 1` exist at a time. There is no recursion.

This is easily fast enough for the constraints.

**Possible improvements (not needed to pass)**

- `dp = curr` copies the whole row. `dp.swap(curr)` would do the same job without the copy.
- The inner loop adds a continuous window of `dp` values. A sliding window or prefix sum would reduce the time to `O(n * target)`.

---

## Things to Remember

- `dp[0] = 1`. With `0` in that place, every answer would be `0`.
- Loop over dice on the outside, so that each die is used exactly once.
- Start `curr` from zero for every new die.
- Order matters here: `1 + 6` and `6 + 1` are counted separately.
- `i` dice can only make sums from `i` to `i * k`.
- `face <= t - i + 1` leaves at least `1` for each earlier die.
- Apply `% mod` inside the loop, not only at the end.
