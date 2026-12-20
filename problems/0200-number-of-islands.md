# 200. Number of Islands

**Difficulty:** Medium · **Topic:** Week 9: Graphs (DFS, BFS & Topological Sort) · [Back to roadmap](../README.md)

## Problem

You get an `m x n` grid of characters where `"1"` is land and `"0"` is water. An island is a group of land cells connected horizontally or vertically (not diagonally), with water all around it. Everything outside the grid counts as water. Return the number of islands.

## Swift signature

```swift
func numIslands(_ grid: [[Character]]) -> Int
```

## Constraints

- `m == grid.length`, `n == grid[i].length`
- `1 <= m, n <= 300`
- `grid[i][j]` is `"0"` or `"1"`.

## Examples

**Example 1**

```
Input:  grid = [["1", "1", "0", "0"], ["1", "0", "0", "1"], ["0", "0", "0", "0"], ["0", "1", "1", "0"]]
Output: 3
```

The top-left block, the lone cell at (1, 3), and the bottom row pair.

**Example 2**

```
Input:  grid = [["1", "0"], ["0", "1"]]
Output: 2
```

Diagonal neighbours don't connect.

**Example 3**

```
Input:  grid = [["0"]]
Output: 0
```

## My solution

```swift
// Write your solution here
```
