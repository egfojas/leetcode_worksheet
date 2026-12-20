# 746. Min Cost Climbing Stairs

**Difficulty:** Easy · **Topic:** Week 10: 1D Dynamic Programming · [Back to roadmap](../README.md)

## Problem

You get an array `cost` where `cost[i]` is the price of standing on step `i`. When you pay for a step, you can then climb 1 or 2 steps from it. You may start on step `0` or step `1` (starting there is free until you pay to leave it). The top of the floor is just past the last step.

Return the minimum total cost to reach the top.

## Swift signature

```swift
func minCostClimbingStairs(_ cost: [Int]) -> Int
```

## Constraints

- `2 <= cost.length <= 1000`
- `0 <= cost[i] <= 999`

## Examples

**Example 1**

```
Input:  cost = [10, 5, 20, 1]
Output: 6
```

Start at step 1 (pay 5), jump 2 to step 3 (pay 1), jump 2 to the top. Total 6.

**Example 2**

```
Input:  cost = [1, 50, 1, 50, 1, 50, 1]
Output: 4
```

Start at step 0 (pay 1), jump to 2 (pay 1), 4 (pay 1), 6 (pay 1), then step past the end.

**Example 3**

```
Input:  cost = [0, 0]
Output: 0
```

## My solution

```swift
// Write your solution here
```
