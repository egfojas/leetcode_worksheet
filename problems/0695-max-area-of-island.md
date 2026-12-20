# 695. Max Area of Island

**Difficulty:** Medium · **Topic:** Week 9: Graphs (DFS, BFS & Topological Sort) · [Back to roadmap](../README.md)

## Problem

You get an `m x n` grid of `0`s (water) and `1`s (land). An island is a group of `1`s connected horizontally or vertically; the edges of the grid are water. The area of an island is how many cells it has. Return the largest island area, or `0` if there is no land.

## Swift signature

```swift
func maxAreaOfIsland(_ grid: [[Int]]) -> Int
```

## Constraints

- `m == grid.length`, `n == grid[i].length`
- `1 <= m, n <= 50`
- `grid[i][j]` is `0` or `1`.

## Examples

**Example 1**

```
Input:  grid = [[1, 1, 0, 1, 1], [1, 0, 0, 0, 1], [0, 0, 0, 1, 1], [0, 0, 0, 0, 0]]
Output: 5
```

The island on the right has 5 cells; the one on the left has 3.

**Example 2**

```
Input:  grid = [[0, 0], [0, 0]]
Output: 0
```

**Example 3**

```
Input:  grid = [[1, 0], [0, 1]]
Output: 1
```

## My solution

```swift
// Write your solution here
```
