# 994. Rotting Oranges

**Difficulty:** Medium · **Topic:** Week 9: Graphs (DFS, BFS & Topological Sort) · [Back to roadmap](../README.md)

## Problem

You get an `m x n` grid where each cell is:

- `0`: empty,
- `1`: a fresh orange,
- `2`: a rotten orange.

Every minute, each fresh orange that is directly up, down, left or right of a rotten orange becomes rotten. Return the minimum number of minutes until no fresh orange is left. If some fresh orange can never rot, return `-1`.

## Swift signature

```swift
func orangesRotting(_ grid: [[Int]]) -> Int
```

## Constraints

- `m == grid.length`, `n == grid[i].length`
- `1 <= m, n <= 10`
- `grid[i][j]` is `0`, `1` or `2`.

## Examples

**Example 1**

```
Input:  grid = [[2, 1, 0], [0, 1, 1], [0, 0, 1]]
Output: 4
```

Minute 1 rots (0,1), minute 2 rots (1,1), minute 3 rots (1,2), minute 4 rots (2,2).

**Example 2**

```
Input:  grid = [[2, 1], [0, 0], [1, 0]]
Output: -1
```

The orange in the bottom-left corner has no path to a rotten one.

**Example 3**

```
Input:  grid = [[0, 2]]
Output: 0
```

There are no fresh oranges at the start.

## My solution

```swift
// Write your solution here
```
