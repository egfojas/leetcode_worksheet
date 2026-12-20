# 57. Insert Interval

**Difficulty:** Medium · **Topic:** Week 12: Intervals & Bit Manipulation · [Back to roadmap](../README.md)

## Problem

You get a list `intervals` of non-overlapping intervals `[start, end]`, sorted by `start`, and one more interval `newInterval`. Add `newInterval` so that the list stays sorted by `start` and still has no overlapping intervals, merging intervals where needed. Return the resulting list (it can be a new array). Intervals that touch at an end point, like `[1, 3]` and `[3, 5]`, overlap.

## Swift signature

```swift
func insert(_ intervals: [[Int]], _ newInterval: [Int]) -> [[Int]]
```

## Constraints

- `0 <= intervals.length <= 10^4`
- `intervals[i].length == 2`, `newInterval.length == 2`
- `0 <= start <= end <= 10^5`
- `intervals` is sorted by `start` and has no overlaps.

## Examples

**Example 1**

```
Input:  intervals = [[1, 2], [4, 6], [7, 10], [12, 14]], newInterval = [5, 8]
Output: [[1, 2], [4, 10], [12, 14]]
```

[5, 8] merges with [4, 6] and [7, 10].

**Example 2**

```
Input:  intervals = [[1, 3], [6, 9]], newInterval = [4, 4]
Output: [[1, 3], [4, 4], [6, 9]]
```

No overlap, so it's just inserted in order.

**Example 3**

```
Input:  intervals = [], newInterval = [2, 7]
Output: [[2, 7]]
```

**Example 4**

```
Input:  intervals = [[0, 2], [3, 5]], newInterval = [2, 3]
Output: [[0, 5]]
```

Touching end points count as overlapping.

## My solution

```swift
// Write your solution here
```
