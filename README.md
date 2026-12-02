# CE101 – LeetCode 121: Best Time to Buy and Sell Stock

**Student:** Haroun boulahıa, ID 230505490
**Course:** CE101 – Algorithms and Computer Programming I, Altınbaş University (Fall 2026)


## Problem

Given an array of daily stock prices, buy once and sell once on a later day to get the largest possible profit. If no profitable trade exists, return 0. You can never sell before buying.

Example: `prices = [2, 4, 1]` gives `2` (buy at 2, sell at 4).

## Files

| File | Description |
|---|---|
| `original.c` | Starter brute-force solution (nested loops) |
| `optimized_time.c` | One-pass solution, faster in time |
| `optimized_space.c` | Same one-pass solution, which already uses the minimum extra space |
| `report.pdf` | Written report answering Questions 1 to 5 |
| `screenshots/test_original.png` | Compile and run output of `original.c` |
| `screenshots/extra_tests.png` | Output of the extra tests |

## How to compile and run

```
gcc -std=c99 -Wall -Wextra original.c -o original
./original

gcc -std=c99 -Wall -Wextra optimized_time.c -o optimized_time
./optimized_time

gcc -std=c99 -Wall -Wextra optimized_space.c -o optimized_space
./optimized_space
```

On Windows, run `original.exe` instead of `./original`.

## Tests

| Input | Expected | Output |
|---|---|---|
| `{7, 1, 5, 3, 6, 4}` | 5 | 5 |
| `{7, 6, 4, 3, 1}` | 0 | 0 |
| `{5}` (edge case: one price) | 0 | 0 |
| `{1, 2}` (edge case: two prices) | 1 | 1 |

## Complexity comparison

| Version | Time | Auxiliary space |
|---|---|---|
| `original.c` | O(n²) | O(n) |
| `optimized_time.c` | O(n) | O(1) |
| `optimized_space.c` | O(n) | O(1) |

## Approach of the optimized version

Walk through the prices once while remembering the lowest price seen so far and the best profit seen so far. For each day, compute the profit of selling today, update the best profit if it is larger, then update the lowest price. The lowest price always comes from an earlier day, so you never sell before buying. Only two integer variables are used, so extra memory does not grow with n.

## AI use

I used Claude as a learning assistant. The full disclosure, including my prompts and how I checked the answers, is in `report.pdf`.
