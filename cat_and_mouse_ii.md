# Cat And Mouse II

LeetCode: https://leetcode.com/problems/cat-and-mouse-ii/

---

## Problem Statement

A cat and a mouse play a game on a grid. The mouse wants the food. The cat wants the mouse, or the food first. Both play as well as possible. Return `true` if the mouse can force a win.

**Inputs**

- `grid`: the board, one string per row.
- `catJump`: the most cells the cat can move in one turn.
- `mouseJump`: the most cells the mouse can move in one turn.

| Cell | Meaning |
|---|---|
| `M` | Mouse start |
| `C` | Cat start |
| `F` | Food |
| `#` | Wall |
| `.` | Empty floor |

**Rules**

- The mouse moves first, then they take turns.
- A move goes up, down, left or right, in one straight line.
- A player can move any distance from 0 to their jump limit. Staying is allowed.
- Nobody can jump over a wall or leave the grid.
- The cat can jump over the mouse without catching it.
- The cat wins if it lands on the mouse, or reaches the food first.
- The cat also wins if the mouse cannot reach the food within 1000 turns.
- The mouse wins if it reaches the food first.

**Examples**

| `grid` | `catJump` | `mouseJump` | Output |
|---|---|---|---|
| `["####F","#C...","M...."]` | 1 | 2 | `true` |
| `["M.C...F"]` | 1 | 4 | `true` |
| `["M.C...F"]` | 1 | 3 | `false` |
| `["C...#","...#F","....#","M...."]` | 2 | 5 | `false` |

**Constraints**

- `1 <= rows, cols <= 8`
- `1 <= catJump, mouseJump <= 8`
- `grid` has only `C`, `F`, `M`, `.` and `#`.
- There is exactly one `C`, one `F` and one `M`.

> Check the LeetCode page for the exact wording. This is a
> summary in my own words.

---

## How to Think

1. **This is a two-player game on a graph.** A game state is (mouse cell, cat cell, whose turn). We want to know who wins from the start state with best play.

2. **The board is tiny.** At most 64 cells, so there are at most `64 * 64 * 2 = 8192` states. We can solve every one of them.

3. **Plain DFS with memo is risky here.** Players can stay or go back, so states form cycles. A state can end up depending on itself.

4. **Work backwards from the finished games.** We already know the winner when the mouse is on the food, the cat is on the food, or the cat is on the mouse. Spread these results to earlier states.

5. **The key rule for a player at their turn:**
   - If **any one** move leads to a win for them, the state is a win.
   - If **all** moves lead to a win for the opponent, the state is a loss.

6. **Count the remaining moves.** To know when "all moves are bad", store how many moves each state has. Subtract one for each bad move found. At zero, the state is lost.

7. **Unsolved states are a draw by endless play.** The mouse never gets the food, so the cat wins. We only return `true` for a proven mouse win.

8. **Hand check: `"M.C...F"`.** Cells are 0 to 6. Mouse is at 0, cat at 2, food at 6, `catJump = 1`.
   - With `mouseJump = 4`, the mouse jumps over the cat: `0 + 4 = 4`.
   - The cat can only reach cells 1, 2 or 3. It cannot touch cell 4.
   - Next mouse turn: `4 + 2 = 6`. That is the food, so the mouse wins.
   - With `mouseJump = 3`, the mouse can only reach cells 0 to 3. The food is out of reach, and cells 1 and 3 are next to the cat. The answer is `false`.

---

## How to Break the Problem

1. Turn each cell into a single number.
2. Build the list of legal moves for the mouse and the cat from every open cell.
3. Create `dp` (who wins) and `degree` (moves left) for every state.
4. Put all finished states into a queue.
5. Process the queue backwards to solve earlier states.
6. Check the start state.

---

## How to Build the Solution

### Step 1: Number the cells and find the pieces

Cell `(i, j)` becomes `pos = i * n + j`. One number is easier to use as an array index than a pair. Walls are skipped.

```cpp
int pos = i * n + j;
if (grid[i][j] == 'M') mouse = pos;
```

The same is done for `cat` and `food`.

### Step 2: Precompute all moves

`mouseMoves[pos]` and `catMoves[pos]` hold every cell reachable in one turn. Staying is added first.

```cpp
mouseMoves[pos].push_back(pos);

for(int step = 1; step <= mouseJump; step++){
    int x = i + dx[k] * step;
    int y = j + dy[k] * step;
    if(/* outside or wall */) break;
    mouseMoves[pos].push_back(x * n + y);
}
```

**Why `break` and not `continue`?** A wall blocks the whole direction. With `continue`, the player would jump over it.

The cat uses the same loop with `catJump`.

### Step 3: Why do we need `dp` and `degree`?

Both are indexed as `[mouse cell][cat cell][turn]`.

| Name | Value | Meaning |
|---|---|---|
| `turn` | 0 | Mouse moves next |
| `turn` | 1 | Cat moves next |
| `dp` | 0 | Not solved yet |
| `dp` | 1 | Mouse wins |
| `dp` | 2 | Cat wins |

`degree` starts as the number of moves the current player has.

```cpp
degree[a][b][0] = mouseMoves[a].size();
degree[a][b][1] = catMoves[b].size();
```

An empty move list means the cell is a wall, so that pair is skipped.

### Step 4: Add the base cases

For every open cell `i` other than the food:

| State | Result | Reason |
|---|---|---|
| `[food][i][1]` | 1 | Mouse just reached the food |
| `[i][food][0]` | 2 | Cat just reached the food |
| `[i][i][0]` | 2 | Cat caught the mouse |
| `[i][i][1]` | 2 | Mouse walked into the cat |

Each one is marked in `dp` and pushed into the queue.

### Step 5: Work backwards

Take a solved state `(a, b, turn)`. Find the states that could have led to it. The player who made that move is the **previous** player.

```cpp
int prevTurn = turn ^ 1;   // flips 0 <-> 1
```

- If `turn == 1`, the mouse moved last. Try every `prevMouse` in `mouseMoves[a]`. The cat stays at `b`.
- If `turn == 0`, the cat moved last. Try every `prevCat` in `catMoves[b]`. The mouse stays at `a`.

**Why can we use the forward move list to go backwards?** Moves are reversible. If you can go from X to Y in a straight clear line, you can go from Y to X.

### Step 5b: Decide the previous state

Already solved states are skipped. Then there are two cases, shown here for the mouse.

```cpp
if(winner == 1){
    dp[pm][pc][prevTurn] = 1;      // one good move is enough
    q.push({pm, pc, prevTurn});
}
else{
    degree[pm][pc][prevTurn]--;    // one bad move removed
    if(degree[pm][pc][prevTurn] == 0){
        dp[pm][pc][prevTurn] = 2;  // every move was bad
        q.push({pm, pc, prevTurn});
    }
}
```

The cat branch is the mirror image, with `winner == 2`.

Each state is solved and pushed **only once**. Nothing is recursive, so cycles cannot trap the search.

### Put it together

1. Read the grid, record `mouse`, `cat`, `food`, and build both move lists.
2. Set up `dp` and `degree`.
3. Push all base cases into the queue `q`.
4. Pop states and solve their previous states until the queue is empty.
5. Return `dp[mouse][cat][0] == 1`.

All variables are local, so nothing needs a reset between test cases.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/cat_and_mouse_ii.cpp

---

## Complexity

Let `N = rows * cols`, at most 64.

- **States:** `64 * 64 * 2 = 8192`.
- **Moves per cell:** at most 7 along the row, 7 along the column and 1 for staying, so 15.
- **Time:** `O(N^2 * (rows + cols))`. That is at most about `8192 * 15 = 122,880` checks.
- **Building moves:** at most `64 * 4 * (8 + 8) = 4096` steps.
- **Real runtime is lower** because walls and grid edges cut moves short, and solved states are skipped.
- **Space:** `O(N^2)` for `dp`, `degree` and the queue, plus `O(N * (rows + cols))` for the move lists.

This is easily fast enough for the constraints.

---

## Things to Remember

- Games with cycles are solved **backwards** from finished states.
- **One** winning move makes a win. **All** moves losing makes a loss.
- `degree` must include the stay move.
- A wall needs `break`, not `continue`.
- When going backwards, the mover is the **previous** player, not the current one.
- A state still at 0 is not a mouse win.

---

## A Note on the 1000-Turn Limit

The code does not count turns. It treats endless play as a cat win, but it would still return `true` for a forced mouse win that needs more than 1000 turns. The solution relies on such a long win not happening on boards this small. This note does not prove that.
