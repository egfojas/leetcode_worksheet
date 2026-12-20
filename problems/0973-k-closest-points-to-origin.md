# 973. K Closest Points to Origin

**Difficulty:** Medium · **Topic:** Week 7: Tries & Heaps (Priority Queues) · [Back to roadmap](../README.md)

## Problem

You get an array `points` where `points[i] = [xi, yi]` is a point on the plane, and an integer `k`. Return the `k` points closest to the origin `(0, 0)`, using ordinary straight-line (Euclidean) distance. You may return them in any order. The set of answer points is guaranteed to be unique.

## Swift signature

```swift
func kClosest(_ points: [[Int]], _ k: Int) -> [[Int]]
```

## Constraints

- `1 <= k <= points.length <= 10^4`
- `-10^4 <= xi, yi <= 10^4`

## Examples

**Example 1**

```
Input:  points = [[3, 4], [1, 1], [-2, 0], [1, -3]], k = 2
Output: [[1, 1], [-2, 0]]
```

Squared distances are 25, 2, 4 and 10, so the two smallest belong to [1, 1] and [-2, 0].

**Example 2**

```
Input:  points = [[0, -1], [5, 5]], k = 1
Output: [[0, -1]]
```

## Notes

You never need the actual square root: comparing `x*x + y*y` gives the same order.

## My solution

```swift
// Write your solution here
```
