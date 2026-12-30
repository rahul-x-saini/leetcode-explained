# Shortest Path to Get All Keys

LeetCode: https://leetcode.com/problems/shortest-path-to-get-all-keys/

---

## Problem Statement

You are given a grid. You start at one cell and must collect **every key** in as few moves as possible.

**Input:** `grid`, an array of strings. Each character is one cell.

| Cell | Meaning | Can you enter it? |
|------|---------|-------------------|
| `.` | Empty cell | Yes |
| `#` | Wall | No |
| `@` | Starting point | Yes |
| `a` to `f` | Key | Yes, and you pick up the key |
| `A` to `F` | Lock | Only if you already hold the matching key |

**Rules:**
- One move goes up, down, left or right by one cell.
- You cannot leave the grid.
- Key `a` opens lock `A`, key `b` opens lock `B`, and so on.
- Return the minimum number of moves to collect all keys.
- Return `-1` if it is not possible.

**Examples:**

| `grid` | Output |
|--------|--------|
| `["@.a..","###.#","b.A.B"]` | `8` |
| `["@..aA","..B#.","....b"]` | `6` |
| `["@Aa"]` | `-1` |
| `["@.a"]` | `2` |

**Constraints:**
- `m == grid.length`, `n == grid[i].length`
- `1 <= m, n <= 30`
- Cells are `.`, `#`, `@` or English letters.
- There is exactly one `@`.
- The number of keys is between `1` and `6`.
- Keys are the first letters of the alphabet, each appears once, and each lock has a matching key.

> Check the LeetCode page for the exact wording. This is a
> summary in my own words.

---

## How to Think

1. **It is a shortest path problem.**
   Every move costs exactly 1. That points to **BFS**, which explores all positions at distance 1, then distance 2, and so on.

2. **A position alone is not enough.**
   Normal grid BFS never visits a cell twice. Here you may need to walk back after picking up a key, because a lock that was closed is now open.

3. **The state is (row, column, keys held).**
   Standing on a cell with key `a` is different from standing there with no keys. They have different futures.

4. **At most 6 keys is a big hint.**
   Each key is either held or not. That is only `2^6 = 64` combinations, so they fit in the bits of one integer.

5. **Traps to watch.**
   A lock blocks you only when its key is missing. A key cell can be crossed again, and using `|` keeps the key counted once. The order of collecting keys is not fixed, and BFS tries every order for you.

6. **Check one example by hand.**
   Take `["@..aA","..B#.","....b"]`.
   - Walk right from `@` at `(0,0)` to `a` at `(0,3)`: **3 moves**.
   - Now lock `A` at `(0,4)` is open.
   - Go `(0,4)`, `(1,4)`, then `b` at `(2,4)`: **3 moves**.
   - Total: `3 + 3 = 6`.

---

## How to Break the Problem

1. Find the start cell and count the keys.
2. Build the target mask that means "all keys collected".
3. Create a visited array over (row, column, keys).
4. Run BFS level by level from the start.
5. For each neighbour, skip walls, outside cells and closed locks.
6. Pick up a key if there is one, and check if all keys are held.
7. Return `-1` if the queue becomes empty.

---

## How to Build the Solution

### Step 1: Find the start and count the keys

Scan the whole grid once. Save the position of `@` in `sr` and `sc`. Track the highest key letter seen.

```cpp
if(ch >= 'a' && ch <= 'f'){
    totalKeys = max(totalKeys, ch - 'a' + 1);
}
```

`ch - 'a' + 1` turns `a` into 1, `b` into 2, and so on. The maximum equals the number of keys because keys are the first letters of the alphabet.

### Step 2: Build the target mask

```cpp
int target = (1 << totalKeys) - 1;
```

Bit 0 stands for key `a`, bit 1 for key `b`. With 3 keys, `(1 << 3) - 1 = 7`, which is `111` in binary. All three bits are on.

### Step 3: Why do we need a 3D visited array?

```cpp
vis[r][c][keys]
```

It stops BFS from processing the same state twice. The third index lets you **return to a cell with a new set of keys**, while still blocking useless loops with the same keys.

### Step 4: Start the BFS

```cpp
q.push({sr, sc, 0});
vis[sr][sc][0] = true;
```

You begin at `@` with no keys, so the mask is `0`. The arrays `dr` and `dc` hold the four directions.

### Step 5: Process one level at a time

```cpp
int sz = q.size();
while(sz--){
    auto [r, c, keys] = q.front();
    q.pop();
    // try all 4 neighbours
}
steps++;
```

`sz` is fixed before the loop starts. So only states at the current distance are processed. New states wait for the next round. This way `steps` always equals the current distance.

The BFS stops when all keys are found or the queue is empty.

### Step 6: Skip moves that are not allowed

```cpp
if(nr < 0 || nc < 0 || nr >= m || nc >= n) continue;
if(ch == '#') continue;
if(!(keys & (1 << (ch - 'A')))) continue;   // only for locks
```

- The bounds check comes first, so `grid[nr][nc]` is always safe to read.
- `keys & (1 << (ch - 'A'))` tests one bit. If it is zero, you do not have that key.
- It is `continue`, not `break`, because the other directions may still work.

### Step 7: Pick up a key

```cpp
int newKeys = keys;
newKeys |= (1 << (ch - 'a'));   // only for key cells
```

`newKeys` is a copy. The current `keys` must stay unchanged for the other three neighbours. So there is **nothing to undo**, unlike backtracking.

`|` turns the bit on. If it is already on, nothing changes.

### Step 8: Check the goal, then add the state

```cpp
if(newKeys == target) return ++steps;

if(!vis[nr][nc][newKeys]){
    vis[nr][nc][newKeys] = true;
    q.push({nr, nc, newKeys});
}
```

- `steps` is the distance of the current cell. The neighbour is one move further, so you return `++steps`. Writing `steps++` would return a value that is one too small.
- The goal is checked as soon as the neighbour is generated. BFS order makes this first hit the shortest one.
- A state is marked visited **when it is pushed**, not when it is popped. This avoids duplicates in the queue.

### Step 9: Put it together

The main function `shortestPathAllKeys` does this:

1. Find `sr`, `sc` and `totalKeys`.
2. Build `target`, `vis` and the queue `q`.
3. Run BFS level by level, carrying the key mask.
4. Return the move count when `newKeys == target`.
5. Return `-1` if the queue empties first.

All variables are local. No class members need to be reset between test cases.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/shortest_path_to_get_all_keys.cpp

---

## Complexity

**Time: `O(m * n * 2^k)`**, where `k` is the number of keys.

- Cells: at most `30 * 30 = 900`.
- Key masks: at most `2^6 = 64`.
- States: `900 * 64 = 57,600`.
- Neighbour checks: `57,600 * 4 = 230,400`.
- The first scan of the grid adds only `900` steps.

The worst case visits every state, for example when the last key cannot be reached and many cells and masks can. Real runs are often smaller. Walls and closed locks cut off moves, and BFS returns as soon as all keys are held.

**Space: `O(m * n * 2^k)`** for `vis` and the queue. There is no recursion.

This is easily fast enough for the given constraints.

---

## Things to Remember

- **State = position + keys.** Position alone gives wrong answers.
- A small count of items (6 keys) usually means **use a bitmask**.
- Keys use `ch - 'a'`. Locks use `ch - 'A'`. Do not mix them.
- Save `q.size()` before the level loop.
- Keep `keys` unchanged and modify a copy, `newKeys`.
- Mark `vis` when pushing into the queue.
- Return `-1` when BFS ends without collecting every key.
