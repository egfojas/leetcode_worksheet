# 74. Search a 2D Matrix

**Difficulty:** Medium · **Topic:** Week 4: Binary Search · [Back to roadmap](../README.md)

## Problem

You get an `m x n` integer matrix with two properties:

- Each row is sorted in non-decreasing order.
- The first value of each row is greater than the last value of the row above it.

Given an integer `target`, return `true` if it appears in the matrix and `false` otherwise. Your solution must run in O(log(m · n)) time.

## Swift signature

```swift
func searchMatrix(_ matrix: [[Int]], _ target: Int) -> Bool
```

## Constraints

- `m == matrix.length`, `n == matrix[i].length`
- `1 <= m, n <= 100`
- `-10^4 <= matrix[i][j], target <= 10^4`

## Examples

**Example 1**

```
Input:  matrix = [[2, 4, 7], [10, 13, 15], [21, 30, 41]], target = 13
Output: true
```

**Example 2**

```
Input:  matrix = [[2, 4, 7], [10, 13, 15], [21, 30, 41]], target = 14
Output: false
```

14 would sit between 13 and 15, but it isn't there.

**Example 3**

```
Input:  matrix = [[1]], target = 0
Output: false
```

## Notes

Tip: the matrix read row by row is one long sorted array.

## My solution

```swift
// Write your solution here
```
