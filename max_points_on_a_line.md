# Max Points On A Line

LeetCode: https://leetcode.com/problems/max-points-on-a-line/

---

## Problem Statement

You are given points on a flat 2D plane. Find the largest number of points that lie on one straight line.

**Input**

- `points` is a list of points.
- `points[i][0]` is the x coordinate of point `i`.
- `points[i][1]` is the y coordinate of point `i`.

**Rules**

- The line can have any direction: horizontal, vertical or slanted.
- The line does not need to pass through the origin.
- All points are different.
- You only return the count, not the line.

**Examples**

| `points` | Output | Why |
|---|---|---|
| `[[1,1],[2,2],[3,3]]` | 3 | All three are on one diagonal |
| `[[1,1],[3,2],[5,3],[4,1],[2,3],[1,4]]` | 4 | `(1,4)`, `(2,3)`, `(3,2)`, `(4,1)` |
| `[[0,0],[0,5],[0,9],[1,1]]` | 3 | Three points share `x = 0` |
| `[[7,7]]` | 1 | Only one point |

**Constraints**

- `1 <= points.length <= 300`
- `points[i].length == 2`
- `-10^4 <= x, y <= 10^4`
- All points are unique.

> Check the LeetCode page for the exact wording. This is a summary in my own words.

---

## How to Think

1. **This is a geometry and counting problem.** We group points by the line they are on and count the biggest group.

2. **The constraints allow O(n²).** With `n <= 300`, there are only 44,850 pairs. Checking every third point for every pair would be O(n³), which we can improve.

3. **Fix one point, then compare directions.** Take `points[i]` as the anchor. If two other points have the same direction from the anchor, all three are on one line.

4. **Do not store the slope as a decimal.** `dy / dx` can have rounding problems, and vertical lines divide by zero. Store the pair `(dx, dy)` in its smallest form. Divide both by their **gcd**.

5. **The same line can look different.** `(2,2)` and `(-3,-3)` are on the same line through the anchor. After reducing, they are `(1,1)` and `(-1,-1)`. We must fix the sign so both become `(1,1)`.

6. **Only look forward.** For anchor `i`, check `j > i`. A line is fully counted when its first point in the array is the anchor.

7. **Check by hand.** In example 2, take anchor `(3,2)`. The later points give:

| Point | `(dx, dy)` | After reduce and sign fix |
|---|---|---|
| `(5,3)` | `(2,1)` | `(2,1)` |
| `(4,1)` | `(1,-1)` | `(1,-1)` |
| `(2,3)` | `(-1,1)` | `(1,-1)` |
| `(1,4)` | `(-2,2)` | `(1,-1)` |

Direction `(1,-1)` appears 3 times. Add the anchor: **3 + 1 = 4**.

---

## How to Break the Problem

1. Handle very small inputs.
2. Pick each point as the anchor.
3. Find the direction from the anchor to every later point.
4. Convert each direction into one standard form.
5. Count equal directions and keep the biggest count.
6. Add the anchor and update the answer.

---

## How to Build the Solution

### Step 1: Handle small inputs

One or two points are always on one line, so the answer is `n`.

```cpp
if(n <= 2) return n;
```

### Step 2: Fix an anchor point

The outer loop picks `points[i]`. Each anchor gets a new map and a new `best`.

```cpp
for(int i = 0; i < n; i++){
    map<pair<int,int>, int> mp;
    int best = 0;
```

### Why do we need the map?

`mp` stores how many points lie in each direction from the current anchor. It must be **fresh for every anchor**. The same direction from a different anchor can be a different, parallel line.

### Step 3: Get the direction to each later point

```cpp
int dx = points[j][0] - points[i][0];
int dy = points[j][1] - points[i][1];
```

The inner loop starts at `j = i + 1`.

### Step 4: Reduce the direction

```cpp
int g = gcd(abs(dx), abs(dy));
dx /= g, dy /= g;
```

`(4,2)`, `(6,3)` and `(2,1)` all become `(2,1)`. `g` is never 0, because the points are unique, so `dx` and `dy` cannot both be 0.

### Step 4b: Fix the sign

```cpp
if(dx == 0) dy = 1;
else if(dx < 0) dx = -dx, dy = -dy;
```

- **Vertical line** (`dx == 0`): after reducing, `dy` is `1` or `-1`. We always use `(0,1)`.
- **Negative `dx`**: flip both signs, so `dx` becomes positive.
- **Horizontal line** (`dy == 0`): the flip rule turns `(-1,0)` into `(1,0)`. No extra case is needed.

### Step 5: Count the direction

```cpp
mp[{dx, dy}]++;
best = max(best, mp[{dx, dy}]);
```

`best` is updated during the loop, so we do not need to scan the map later.

### Step 6: Add the anchor

```cpp
ans = max(ans, best + 1);
```

`best` counts only the other points. The `+ 1` counts the anchor itself.

### Put it together

1. Read `n` and return early if `n <= 2`.
2. Set `ans = 0`.
3. For each anchor `i`, create an empty `mp` and set `best = 0`.
4. For each `j > i`, reduce the direction, fix its sign and count it.
5. Update `ans` with `best + 1`.
6. Return `ans`.

There is no recursion and there are no class member variables to reset.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/max_points_on_a_line.cpp

---

## Complexity

**Time: O(n² × (log C + log n))**, where `C` is the largest coordinate difference.

- Pairs checked: `300 × 299 / 2 = 44,850`.
- Each `gcd` costs O(log C), with `C <= 20,000`.
- Each map operation costs O(log n). The map holds at most 299 keys, so this is about 9 levels.

**Worst case:** most directions from each anchor are different, so the map grows large. The code has no early exit, so all 44,850 pairs are always checked.

**Space: O(n)** for the map. At most 299 entries exist at one time. There is no recursion stack.

This is easily fast enough for `n = 300`.

**Optional improvement:** anchor `i` can give at most `n - i` points. So the outer loop could stop once `ans >= n - i`. Your solution is correct without this.

---

## Things to Remember

- **Never rely on decimal slopes** when an exact integer pair works.
- Reduce `(dx, dy)` using the **gcd of absolute values**.
- Give each direction **one sign form**, or one line gets counted as two.
- Vertical lines must all become `(0,1)`.
- Use a **new map for each anchor**.
- Return `best + 1`, not `best`.
