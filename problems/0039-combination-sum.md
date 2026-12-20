# 39. Combination Sum

**Difficulty:** Medium · **Topic:** Week 8: Backtracking · [Back to roadmap](../README.md)

## Problem

You get an array `candidates` of **distinct** integers and an integer `target`. Return every unique combination of candidates that adds up to `target`. Each candidate may be used **any number of times**. Two combinations are the same if they use each number the same number of times, so `[2, 3]` and `[3, 2]` count once. Return the combinations in any order.

The inputs are chosen so that there are fewer than 150 combinations.

## Swift signature

```swift
func combinationSum(_ candidates: [Int], _ target: Int) -> [[Int]]
```

## Constraints

- `1 <= candidates.length <= 30`
- `2 <= candidates[i] <= 40`
- All candidates are distinct.
- `1 <= target <= 40`

## Examples

**Example 1**

```
Input:  candidates = [2, 3, 5], target = 8
Output: [[2, 2, 2, 2], [2, 3, 3], [3, 5]]
```

**Example 2**

```
Input:  candidates = [4, 6], target = 7
Output: []
```

No combination of 4s and 6s makes an odd number.

**Example 3**

```
Input:  candidates = [7], target = 7
Output: [[7]]
```

## My solution

```swift
// Write your solution here
```
