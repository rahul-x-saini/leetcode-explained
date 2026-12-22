# Burst Balloons

LeetCode: https://leetcode.com/problems/burst-balloons/

---

## Problem Statement

You have a row of balloons. Each balloon has a number on it. You must burst all of them, one at a time, and collect as many coins as possible.

**Input:**

- `nums`: an array where `nums[i]` is the number on the `i`-th balloon.

**Rules:**

- Bursting a balloon gives `left * current * right` coins.
- `left` and `right` are the nearest balloons on each side that are **still there**.
- If there is no balloon on a side, use `1` for that side.
- After a balloon bursts, its two neighbours become adjacent.
- Return the maximum total coins.

**Examples:**

| `nums` | Output |
|---|---|
| `[3,1,5,8]` | `167` |
| `[1,5]` | `10` |
| `[7]` | `7` |
| `[3,1,5]` | `35` |

**Constraints:**

- `1 <= nums.length <= 300`
- `0 <= nums[i] <= 100`

> Check the LeetCode page for the exact wording. This is a
> summary in my own words.

---

## How to Think

1. **This is interval DP.** The order of bursting matters, and each burst changes who is next to whom. We solve small ranges first and use them to build bigger ranges.

2. **The constraints rule out trying every order.** With 300 balloons there are `300!` orders. But `n = 300` is small enough for an `O(n³)` solution.

3. **Thinking about the first burst does not work well.** If you burst balloon `k` first, its left and right sides become neighbours. The two sides now affect each other, so they are not separate subproblems.

4. **Think about the last burst instead.** Pick the balloon `k` that bursts **last** inside a range. Until then, `k` stays in place and works as a wall. The left side and the right side never touch each other.

5. **The boundaries are not burst.** Let `(i, j)` mean: burst everything strictly between `i` and `j`. Balloons `i` and `j` are still there. So when `k` is last, its neighbours are exactly `i` and `j`.

6. **Add a fake `1` at both ends.** This handles the edge rule without any `if` checks.

7. **Check one example by hand.** For `[3,1,5]`, the padded array is `[1,3,1,5,1]`. Try each balloon as the last one:

| Last balloon | Left part | Right part | Last burst | Total |
|---|---|---|---|---|
| `3` | `0` | `30` | `1*3*1 = 3` | `33` |
| `1` | `3` | `5` | `1*1*1 = 1` | `9` |
| `5` | `30` | `0` | `1*5*1 = 5` | `35` |

The best is `35`, with `5` burst last.

---

## How to Break the Problem

1. Add a `1` to the front and back of `nums`.
2. Create a `dp` table for every pair of boundaries.
3. Process ranges from short to long.
4. For each range, try every balloon inside it as the last one.
5. Return the answer for the full range.

---

## How to Build the Solution

### Step 1: Pad the array

```cpp
int n = nums.size();

nums.insert(nums.begin(), 1);
nums.push_back(1);
```

`n` is saved **before** padding, so it is the original number of balloons. The new array has size `n + 2`. The real balloons are at indices `1` to `n`. Indices `0` and `n + 1` are the fake ones, and they are never burst.

### Step 2: Why do we need a dp array?

```cpp
vector<vector<int>> dp(n + 2, vector<int>(n + 2, 0));
```

`dp[i][j]` is the **maximum coins from bursting all balloons strictly between `i` and `j`**.

The same range shows up inside many bigger ranges. Storing it means we calculate it only once.

**Base case:** if `j = i + 1`, there is nothing between them. The value stays `0`.

### Step 3: Loop over range length

```cpp
for(int len = 2; len < n + 2; len++){
```

`len` is the distance `j - i`, not the number of balloons. A range has `len - 1` balloons inside it.

- It starts at `2`, the first length with a balloon inside.
- It ends at `n + 1`, which is the full range from `0` to `n + 1`.

Short ranges must come first, because long ranges read their values.

### Step 4: Pick the boundaries

```cpp
for(int i = 0; i + len < n + 2; i++){
    int j = i + len;
```

`i` is the left boundary and `j` is the right boundary. The condition `i + len < n + 2` keeps `j` inside the array.

### Step 5: Choose the last balloon

```cpp
for(int k = i + 1; k < j; k++){
```

`k` goes over every balloon **strictly inside** the range. It never equals `i` or `j`, because those must survive.

### Step 5b: Combine the three parts

```cpp
dp[i][j] = max(dp[i][j],
    dp[i][k] + dp[k][j] + nums[i] * nums[k] * nums[j]);
```

- `dp[i][k]`: best coins from the left side.
- `dp[k][j]`: best coins from the right side.
- `nums[i] * nums[k] * nums[j]`: coins from bursting `k` last.

Why `nums[i]` and `nums[j]`, and not `nums[k - 1]` and `nums[k + 1]`? By the time `k` bursts, everything else in the range is gone. Its only neighbours are the two boundaries.

Both `dp[i][k]` and `dp[k][j]` are shorter ranges, so they are already filled.

### Step 6: Put it together

1. Save the original size in `n`.
2. Pad `nums` with `1` on both sides.
3. Create `dp` filled with `0`. It is a local variable, so nothing needs a reset between calls.
4. Fill it by increasing `len`, trying every `k` as the last burst.
5. Return `dp[0][n + 1]`, which covers every real balloon.

```cpp
return dp[0][n + 1];
```

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/burst_balloons.cpp

---

## Complexity

**Time: `O(n³)`**

- There are three nested loops: `len`, `i`, and `k`.
- The loops visit every triple `i < k < j` from `n + 2` indices.
- For `n = 300`, that is `302 * 301 * 300 / 6 = 4,545,100` updates.

The loops have no early exit, so every input of the same size does the same amount of work. The worst case is simply `n = 300`.

**Space: `O(n²)`**

- The `dp` table has `302 * 302 = 91,204` integers.
- There is no recursion, so there is no recursion stack.

About 4.5 million simple updates is easily fast enough for these constraints.

---

## Things to Remember

- Think about which balloon bursts **last**, not first.
- `dp[i][j]` **excludes** both `i` and `j`.
- Pad with `1` on both sides to remove edge cases.
- Save `n` before changing the size of `nums`.
- Fill by range length, so smaller ranges are ready first.
- The last burst uses `nums[i]` and `nums[j]`, not the original neighbours.
- `nums` is passed by reference, so this solution changes the caller's array.
