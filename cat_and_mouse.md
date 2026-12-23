# Cat And Mouse

LeetCode: https://leetcode.com/problems/cat-and-mouse/

---

## Problem Statement

A mouse and a cat play a game on an undirected graph. They take turns, and both play in the best possible way. We have to find who wins.

**Input:**

- `graph[i]` is the list of nodes connected to node `i`.
- Node `0` is the **hole**.
- The mouse starts at node `1`.
- The cat starts at node `2`.

**Rules:**

- The mouse moves first.
- On each turn, the player must move to a neighbor node.
- The cat can never move into the hole (node `0`).
- If the mouse reaches the hole, the **mouse wins**.
- If the cat and mouse are on the same node, the **cat wins**.
- If the game can go on forever by repeating positions, it is a **draw**.

| Return value | Meaning   |
|--------------|-----------|
| `1`          | Mouse wins |
| `2`          | Cat wins   |
| `0`          | Draw       |

**Examples:**

| `graph` | Output |
|---------|--------|
| `[[2,5],[3],[0,4,5],[1,4,5],[2,3],[0,2,3]]` | `0` |
| `[[1,3],[0],[3],[0,2]]` | `1` |
| `[[2],[2],[0,1]]` | `2` |
| `[[1,2],[0,2],[0,1]]` | `1` |

**Constraints:**

- `3 <= graph.length <= 50`
- `1 <= graph[i].length < graph.length`
- No self-loops and no repeated neighbors.
- The mouse and the cat can always move.

> Check the LeetCode page for the exact wording. This is a
> summary in my own words.

---

## How to Think

1. **This is a two-player game on a graph.** Each player wants to win. If winning is not possible, they want a draw.
2. **A state is more than two positions.** We need the mouse node, the cat node and whose turn it is. So a state is `(m, c, turn)`.
3. **The graph is small.** `n <= 50` gives only `50 * 50 * 2 = 5000` states. We can solve every one of them.
4. **Simple recursion has a trap.** The players can walk in circles. A DFS can come back to a state that is still being solved, and caching that answer can give wrong results.
5. **Work backwards from the endings.** We already know the result of the final states. From them, we find the states that lead to them.
6. **A player wins with one good move, but loses only when all moves are bad.** If any move leads to my win, I take it. I am a loser only after every move is proven to lead to the opponent's win.
7. **Whatever is never decided is a draw.** Nobody can force a win from those states.
8. **Worked check:** take `graph = [[2],[2],[0,1]]`.
   - The mouse is at `1`, the cat is at `2`, and it is the mouse's turn.
   - The mouse has only `1` move: go to node `2`.
   - The cat is already on node `2`, so that move loses.
   - Good moves left: `1 - 1 = 0`. So the **cat wins**, and the answer is `2`.

---

## How to Break the Problem

1. Make a table to store the result of every state.
2. Count how many moves each state has.
3. Put all the finished states (mouse wins, cat wins) into a queue.
4. Take states from the queue and find their previous states.
5. Decide each previous state if we can, and push it into the queue.
6. Return the result of the starting state.

---

## How to Build the Solution

### Step 1: Create the tables and the queue

- `dp[m][c][turn]` stores the result: `0` draw or unknown, `1` mouse wins, `2` cat wins.
- `degree[m][c][turn]` stores how many moves are not yet proven bad for the player whose turn it is.
- `turn = 0` means the mouse moves. `turn = 1` means the cat moves.
- `q` holds states whose result is final.

### Why do we need `degree`?

A player loses only when **every** move loses. `degree` counts the remaining moves. Each time one move is proven bad, we subtract `1`. At `0`, there is no escape.

### Step 2: Count the moves of each state

```cpp
degree[m][c][0] = graph[m].size();

for(int next : graph[c]){
    if(next != 0) degree[m][c][1]++;
}
```

- The mouse can go to any neighbor.
- The cat cannot go to the hole, so node `0` is **not counted**. If we counted it, the cat's `degree` could never reach `0` in states next to the hole.
- `c` starts from `1` because the cat is never at node `0`.

### Step 3: Add the states where the mouse has won

```cpp
dp[0][pos][1] = 1;
q.push({0, pos, 1});
```

The mouse is in the hole. It has just moved there, so now it is the cat's turn (`turn = 1`).

### Step 3b: Add the states where the cat has won

```cpp
dp[pos][pos][turn] = 2;
q.push({pos, pos, turn});
```

Both are on the same node. This can happen after either player moves, so we add both values of `turn`. `pos` starts from `1` because meeting at the hole is not possible.

These two groups are the **base cases** of the whole solution.

### Step 4: Process the queue

```cpp
auto [m, c, turn] = q.front();
q.pop();
int winner = dp[m][c][turn];
```

This is a BFS that runs **backwards**. There is no recursion and nothing to undo. For each solved state, we ask: who moved last to reach it?

### Step 4b: The previous move was by the mouse

If `turn == 1`, the cat moves now, so the mouse moved just before. The cat stayed at `c`. The mouse came from a neighbor of `m`.

```cpp
if (dp[pm][pc][prevTurn] != 0) continue;

if(winner == 1){
    dp[pm][pc][prevTurn] = 1;
    q.push({pm, pc, prevTurn});
}
else{
    degree[pm][pc][prevTurn]--;
    if(degree[pm][pc][prevTurn] == 0){
        dp[pm][pc][prevTurn] = 2;
        q.push({pm, pc, prevTurn});
    }
}
```

- **Already solved?** Skip it with `continue`, not `break`. The other neighbors still need to be checked.
- **`winner == 1`:** the mouse has a move that wins. It will take it.
- **Otherwise:** this move is bad for the mouse. Reduce `degree`. If no moves remain, the cat wins.

### Step 4c: The previous move was by the cat

If `turn == 0`, the cat moved just before. The mouse stayed at `m`. The cat came from a neighbor of `c`.

```cpp
if(prevCat == 0) continue;
```

The cat can never be in the hole, so it could not have come from there.

The rest mirrors Step 4b:

- If `winner == 2`, the cat picks this move, so the previous state is a cat win.
- Otherwise, reduce `degree`. At `0`, the mouse wins.

### Step 5: Put it together

1. Read `n` and create `dp`, `degree` and `q`. They are all local, so nothing has to be reset between test cases.
2. Fill `degree` for every state where the cat is not in the hole.
3. Push all the mouse-win and cat-win states.
4. Run the backward BFS until the queue is empty.
5. Return `dp[1][2][0]`: mouse at `1`, cat at `2`, mouse to move. If it was never decided, it is still `0`, which means draw.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/cat_and_mouse.cpp

---

## Complexity

**Time complexity: O(n³)**

- States: `50 * 50 * 2 = 5000`.
- Each state is pushed into the queue at most once.
- Each popped state checks at most `49` neighbors.
- Worst case: about `5000 * 49 = 245,000` checks.
- Filling `degree` also takes at most about `50 * 49 * 49 = 120,000` steps.

The real runtime is usually lower. Not all states get solved (draw states are never pushed), and most graphs have far fewer than `49` neighbors per node.

**Space complexity: O(n²)**

- `dp` and `degree` hold `5000` values each.
- The queue holds at most `5000` states.
- There is no recursion stack.

This is easily fast enough for `n <= 50`.

---

## Things to Remember

- A game state needs **both positions and the turn**.
- When a game can loop, **work backwards** from the end states.
- **One winning move** is enough to win. **All moves must fail** to lose.
- Do not count node `0` in the cat's moves.
- Check `dp != 0` before touching `degree`, so solved states are not changed.
- Unsolved states are **draws**. No extra cycle detection is needed.
