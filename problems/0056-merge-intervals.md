# 56. Merge Intervals

**Difficulty:** Medium · **Topic:** Week 12: Intervals & Bit Manipulation · [Back to roadmap](../README.md)

## Problem

You get an array `intervals` where `intervals[i] = [start, end]`. The array is **not** necessarily sorted. Merge every group of overlapping intervals and return the non-overlapping intervals that cover exactly the same ranges. Intervals that touch at an end point, like `[1, 3]` and `[3, 5]`, overlap. The result can be in any order.

## Swift signature

```swift
func merge(_ intervals: [[Int]]) -> [[Int]]
```

## Constraints

- `1 <= intervals.length <= 10^4`
- `intervals[i].length == 2`
- `0 <= start <= end <= 10^4`

## Examples

**Example 1**

```
Input:  intervals = [[6, 8], [1, 4], [12, 13], [7, 10], [2, 3]]
Output: [[1, 4], [6, 10], [12, 13]]
```

**Example 2**

```
Input:  intervals = [[0, 3], [3, 7]]
Output: [[0, 7]]
```

Touching intervals merge.

**Example 3**

```
Input:  intervals = [[5, 5]]
Output: [[5, 5]]
```

## My solution

```swift
// Write your solution here
```
