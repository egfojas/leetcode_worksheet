# 322. Coin Change

**Difficulty:** Medium · **Topic:** Week 10: 1D Dynamic Programming · [Back to roadmap](../README.md)

## Problem

You get an array `coins` of coin values and an integer `amount`. You have an unlimited supply of each coin. Return the fewest coins needed to add up to exactly `amount`, or `-1` if it can't be done. An `amount` of 0 needs 0 coins.

## Swift signature

```swift
func coinChange(_ coins: [Int], _ amount: Int) -> Int
```

## Constraints

- `1 <= coins.length <= 12`
- `1 <= coins[i] <= 2^31 - 1`
- `0 <= amount <= 10^4`

## Examples

**Example 1**

```
Input:  coins = [1, 6, 9], amount = 12
Output: 2
```

6 + 6. Greedy (9 + 1 + 1 + 1) would need 4 coins.

**Example 2**

```
Input:  coins = [2, 4], amount = 7
Output: -1
```

Only even totals are possible.

**Example 3**

```
Input:  coins = [3], amount = 0
Output: 0
```

## My solution

```swift
// Write your solution here
```
