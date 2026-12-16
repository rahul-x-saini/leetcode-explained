# Number of Valid Move Combinations On Chessboard

LeetCode: https://leetcode.com/problems/number-of-valid-move-combinations-on-chessboard/

---

## Problem Statement

You have an `8 x 8` chessboard with `n` pieces on it. Each piece is a **rook**, a **bishop** or a **queen**.

- `pieces[i]` is the type of the i-th piece.
- `positions[i] = [r, c]` is its starting square (1-based row and column).

Every piece must choose a **destination square** and travel towards it in a straight line:

| Piece  | Directions it can travel                                   |
|--------|------------------------------------------------------------|
| Rook   | up, down, left, right (4 directions)                       |
| Bishop | the 4 diagonals                                            |
| Queen  | all 8 directions (straight + diagonal)                     |

Rules:

- A piece may also choose **its own square** as the destination (it stays still).
- All pieces start moving at the same time. Every second, each piece that has not reached its destination moves exactly **one square** towards it.
- A combination of moves (one destination per piece) is **invalid** if, at any moment, two or more pieces are on the same square.
- Two adjacent pieces swapping squares in a single second is **allowed**.

Return the number of **valid move combinations**.

**Examples**

| pieces                | positions            | Output |
|-----------------------|----------------------|--------|
| `["rook"]`            | `[[1,1]]`            | 15     |
| `["queen"]`           | `[[1,1]]`            | 22     |
| `["bishop"]`          | `[[4,3]]`            | 12     |
| `["rook","rook"]`     | `[[1,1],[8,8]]`      | 223    |

**Constraints**

- `1 <= n <= 4`
- `1 <= r, c <= 8`
- No two pieces start on the same square.
- There is at most one queen on the board.

> Check the LeetCode page for the exact wording. This is a summary in my own words.

---

## How to Think

**1. This is a counting problem on a tiny search space.**
`n <= 4`, the board is only `8 x 8`, and there is at most one queen. That is a strong hint that plain brute force (enumerate everything, check each one) is the intended solution. No clever formula is needed.

**2. A "move" is just a destination square.**
For one piece, choosing a destination means choosing a direction and how many steps to go. Check example 1: a rook in the corner `(1,1)` has 7 squares to the right, 7 squares down, plus staying put = `7 + 7 + 1 = 15`. The queen adds 7 diagonal squares: `22`.

**3. Validity depends on time, not only on the final squares.**
Two pieces can finish on different squares but still cross the same square at the same second on the way. So we cannot just look at destinations. We have to **simulate second by second**.

**4. A piece that has arrived stays there.**
It still blocks other pieces, so its position after arriving must keep being compared with everyone else's.

**5. Swapping is not a collision.**
If two pieces swap adjacent squares in one second, they are never on the same square at a whole second, so checking whole seconds is enough.

**6. Easy pruning.**
If two pieces pick the same destination, they will definitely collide at the end. We can reject that choice early instead of simulating.

**7. Beware of double counting.**
"Stay in place" (0 steps) looks the same no matter which direction was picked. If we enumerate by direction first, the same set of destinations can appear several times. We must count each destination combination **once**.

Example 4 shows the idea. Each rook has 15 destinations, so there are `15 x 15 = 225` combinations. Two of them are invalid because both rooks end on the same square: `(8,1)` and `(1,8)`. So `225 - 2 = 223`.

---

## How to Break the Problem

1. **Describe one piece.** Which directions can it use? (rook 4, bishop 4, queen 8)
2. **Choose a direction for every piece.** This gives the *direction combinations*. With at most one queen there are at most `8 x 4 x 4 x 4 = 512` of them.
3. **For each direction combination, choose how many steps each piece walks.** This gives the *destination combinations*. A backtracking search handles this.
4. **Reject bad destinations early.** Skip a square that another piece already chose as its destination.
5. **Check a full choice by simulation.** Move all pieces second by second and look for two on the same square.
6. **Count each destination combination once.** Use a set to remove duplicates (mainly caused by "stay in place").

---

## How to Build the Solution

### Step 1: Directions per piece type

```cpp
Kpiece_To_kDirs = {
    "rook":   {{1,0},{-1,0},{0,1},{0,-1}},
    "bishop": {{1,1},{1,-1},{-1,1},{-1,-1}},
    "queen":  all 8 of the above
};
```

A map from piece name to its list of `(dx, dy)` direction vectors.

### Step 2: Build all direction combinations

`Generate_Direction_Combinations` is a recursion over pieces.

- At piece `i`, try every direction that piece can use, push it onto `path`, recurse to piece `i + 1`, then pop it (backtrack).
- When `i == pieces.size()`, `path` holds one direction per piece, so save it in `Direction_Combinations`.

### Step 3: For every direction combination, pick the destinations

`Generate_Destination_combinations` loops over `Direction_Combinations` and calls `generate_combinations_for_directions_combination` for each one.

### Step 4: Backtrack over step counts

Inside `generate_combinations_for_directions_combination(i, ...)`:

```cpp
for (int s = 0; ; s++) {
    nr = r + dx * s;  nc = c + dy * s;
    if (off the board) break;                 // went past the edge, stop this piece
    if (seen_destination has (nr, nc)) continue;  // another piece already ends here

    // choose
    seen_destination.insert({nr, nc});
    steps.push_back(s);
    destinationCombination.push_back({nr, nc});

    recurse(i + 1);

    // undo
    destinationCombination.pop_back();
    steps.pop_back();
    seen_destination.erase({nr, nc});
}
```

- `s = 0` means the piece stays where it is.
- It uses `continue`, not `break`, when a square is taken. A square farther along the same line may still be free, because the piece only passes through the taken square, it does not stop on it.

### Step 4b: Full assignment, validate and count

When `i == positions.size()`, every piece has a destination and a step count:

```cpp
if (isValid(positions, dir_comb, steps)) {
    if (seen.insert(destinationCombination).second) ans++;
}
```

### Step 5: `isValid`, the time simulation

```cpp
maxTime = max(steps);
for t in 0..maxTime:
    for every pair (i, j):
        pos_i = start_i + dir_i * min(t, steps[i]);
        pos_j = start_j + dir_j * min(t, steps[j]);
        if (pos_i == pos_j) return false;
return true;
```

- `min(t, steps[i])` is the key trick. The piece moves one square per second until it has walked `steps[i]` squares, then stays at its destination.
- We stop at `maxTime`, because after that nobody moves any more.

### Step 6: Why the `seen` set?

When a piece stays put (`s = 0`), its destination is the same for **every** direction. So the same destination combination can be reached through several different direction combinations.

For a piece with `s > 0`, the destination decides the direction uniquely. So validity of a destination combination is the same no matter which direction combination produced it. Inserting each combination into `seen` and counting only when the insert is new gives the right count.

### Step 7: Put it together

`countCombinations`:

1. Reset `ans = 0` (it is a class member, so it must be reset for each call).
2. Build the direction map.
3. Generate all direction combinations.
4. Generate and validate all destination combinations.
5. Return `ans`.

Full C++ solution here: https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/number_of_valid_move_combinations_on_chessboard.cpp

---

## Complexity

- Direction combinations: at most `8 x 4 x 4 x 4 = 512`.
- Per direction combination: at most `8^4 = 4096` destination choices (each piece has at most 8 squares along a line, including staying).
- Each validation: at most 7 seconds x 6 pairs of pieces.

Worst case is roughly 2 million full assignments, each with a few cheap comparisons. In practice it is far less, because the board edge cuts the number of steps and the destination pruning removes many branches. This is fast enough for the constraints.

---

## Things to Remember

- Count **destinations**, not paths, and count each combination once.
- Use `continue` (not `break`) when a square is already another piece's destination.
- Simulate with `min(t, steps[i])` so arrived pieces stay put and still block others.
- Swapping adjacent pieces is valid, and checking whole seconds already allows it.
- Reset the class member `ans` at the start of every call.
