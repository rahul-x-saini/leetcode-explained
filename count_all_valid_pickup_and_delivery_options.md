# Count All Valid Pickup and Delivery Options

LeetCode: https://leetcode.com/problems/count-all-valid-pickup-and-delivery-options/

---

## Problem Statement

You have `n` orders. Each order has two events:

- a **pickup** (`P`)
- a **delivery** (`D`)

You must arrange all `2n` events in one sequence. Count how many sequences are valid.

**Input:** a single integer `n`, the number of orders.

**Rules:**

- Every pickup appears exactly once.
- Every delivery appears exactly once.
- For each order `i`, `Pi` must come before `Di`.
- Events of different orders can be mixed in any way.
- The answer can be huge, so return it modulo `10^9 + 7`.

| Event | Meaning | Restriction |
|-------|---------|-------------|
| `Pi` | Pick up order `i` | Must be before `Di` |
| `Di` | Deliver order `i` | Must be after `Pi` |

**Examples:**

| Input `n` | Output |
|-----------|--------|
| 1 | 1 |
| 2 | 6 |
| 3 | 90 |
| 4 | 2520 |

**Constraints:**

- `1 <= n <= 500`

> Check the LeetCode page for the exact wording. This is a
> summary in my own words.

---

## How to Think

1. **This is a counting problem.**
   We do not need to build the sequences. We only need to know how many there are.

2. **Brute force is impossible.**
   `n` can be 500, so there are 1000 events. We cannot try every arrangement. We need a formula or a simple loop.

3. **Add one order at a time.**
   Suppose we already have a valid sequence for `i - 1` orders. Now we insert `Pi` and `Di`. The old events keep their order, so they stay valid.

4. **Count the gaps.**
   A sequence of `i - 1` orders has `2(i - 1)` events. That gives `2i - 1` gaps: before, between and after the events.

5. **Count the ways to place the new pair.**
   Let `g = 2i - 1` be the number of gaps.
   - Both events in the same gap: `g` ways. The order is fixed as `Pi Di`.
   - Events in two different gaps: `g * (g - 1) / 2` ways. `Pi` takes the earlier gap.

   Total: `g * (g + 1) / 2`. Since `g + 1 = 2i`, this becomes **`i * (2i - 1)`**.

6. **Hidden trap: overflow.**
   The product grows very fast. Use `long long` and take the modulo after every step.

7. **Worked check for `n = 2`.**
   Start with `P1 D1`. It has 3 gaps: `_ P1 _ D1 _`.

   | Placement | Sequence |
   |-----------|----------|
   | Same gap (first) | `P2 D2 P1 D1` |
   | Same gap (middle) | `P1 P2 D2 D1` |
   | Same gap (last) | `P1 D1 P2 D2` |
   | First and middle | `P2 P1 D2 D1` |
   | First and last | `P2 P1 D1 D2` |
   | Middle and last | `P1 P2 D1 D2` |

   That is `3 + 3 = 6`. The formula agrees: `2 * (2*2 - 1) = 6`.

---

## How to Break the Problem

1. Keep a running answer for the orders added so far.
2. Add orders one by one, from `1` to `n`.
3. For order `i`, multiply by the number of ways to insert it.
4. Take the modulo after each multiplication step.
5. Return the final answer.

---

## How to Build the Solution

### Step 1: Set up the running answer

```cpp
long long ans = 1;
int mod = 1e9 + 7;
```

- `ans` is the number of valid sequences for the orders added so far.
- It starts at `1`. With zero orders there is exactly one sequence: the empty one.
- `mod` is `10^9 + 7`, as the problem asks.

### Step 2: Add the orders one at a time

```cpp
for(int i = 1; i <= n; i++){
```

- `i` is the order we are adding now.
- The loop includes `n`, so we use `<=`.

### Step 3: Multiply by the ways to insert order i

```cpp
ans = (ans * i * (2 * i - 1)) % mod;
```

- `i * (2 * i - 1)` is the number of ways to place `Pi` and `Di`.
- Each old sequence gives that many new sequences. So we **multiply**, not add.
- No new sequence is counted twice. If you remove `Pi` and `Di`, you get back exactly one old sequence.

| `i` | Ways `i * (2i - 1)` | `ans` |
|-----|---------------------|-------|
| 1 | 1 | 1 |
| 2 | 6 | 6 |
| 3 | 15 | 90 |
| 4 | 28 | 2520 |

### Step 3b: Why do we need long long?

- Before multiplying, `ans` is below `10^9 + 7`.
- `i` is at most `500` and `2i - 1` is at most `999`.
- The product is at most about `5 * 10^14`.
- An `int` cannot hold this. A `long long` can.

`ans` comes first in the expression. So the whole multiplication is done in `long long`.

### Step 4: Put it together

1. Start with `ans = 1`.
2. Loop `i` from `1` to `n`.
3. Multiply `ans` by `i * (2i - 1)` and take the modulo.
4. Return `ans`.

There is no recursion and there are no class-member variables, so nothing needs to be reset.

Full C++ solution here:
https://github.com/rahul-x-saini/leetcode-deep-dive/blob/main/count_all_valid_pickup_and_delivery_options.cpp

---

## Complexity

- **Time:** `O(n)`. The loop runs `n` times with constant work each time.
- **Worst case:** `n = 500`, which is only 500 iterations. There is no pruning or early exit.
- **Space:** `O(1)`. We use only a few variables.

This is easily fast enough for the constraints.

---

## Things to Remember

- For "count valid arrangements", try **adding one item at a time** and count the ways to insert it.
- A sequence with `k` events has `k + 1` gaps.
- `Pi` before `Di` fixes their order, so a pair in one gap has only one arrangement.
- The factor for order `i` is `i * (2i - 1)`.
- Apply the modulo inside the loop, not only at the end.
- Use `long long` for the multiplication to avoid overflow.
- A shortcut view: the total is `(2n)! / 2^n`, because each pair is in the right order half the time.
