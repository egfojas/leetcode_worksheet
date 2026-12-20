# 435. Non-overlapping Intervals

**Difficulty:** Medium · **Topic:** Week 12: Intervals & Bit Manipulation · [Back to roadmap](../README.md)

## Problem

You get an array `intervals` where `intervals[i] = [start, end]`. Return the **minimum** number of intervals you must remove so that none of the remaining intervals overlap. Here, intervals that only touch at an end point, like `[1, 3]` and `[3, 5]`, do **not** overlap.

## Swift signature

```swift
func eraseOverlapIntervals(_ intervals: [[Int]]) -> Int
```

## Constraints

- `1 <= intervals.length <= 10^5`
- `intervals[i].length == 2`
- `-5 * 10^4 <= start < end <= 5 * 10^4`

## Examples

**Example 1**

```
Input:  intervals = [[1, 10], [2, 4], [4, 6], [7, 9]]
Output: 1
```

Remove [1, 10] and the rest don't overlap.

**Example 2**

```
Input:  intervals = [[3, 5], [3, 5], [3, 5]]
Output: 2
```

Keep one copy of [3, 5] and remove the other two.

**Example 3**

```
Input:  intervals = [[1, 2], [2, 3]]
Output: 0
```

Touching at 2 is not an overlap.

## My solution

```swift
// Write your solution here
```
