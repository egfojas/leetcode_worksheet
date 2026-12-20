# 207. Course Schedule

**Difficulty:** Medium · **Topic:** Week 9: Graphs (DFS, BFS & Topological Sort) · [Back to roadmap](../README.md)

## Problem

There are `numCourses` courses, numbered `0` to `numCourses - 1`. You get an array `prerequisites` where `prerequisites[i] = [a, b]` means you must finish course `b` before you can take course `a`. Return `true` if there is an order that lets you finish every course, otherwise `false`.

## Swift signature

```swift
func canFinish(_ numCourses: Int, _ prerequisites: [[Int]]) -> Bool
```

## Constraints

- `1 <= numCourses <= 2000`
- `0 <= prerequisites.length <= 5000`
- `prerequisites[i].length == 2`
- `0 <= a, b < numCourses`
- All pairs are unique.

## Examples

**Example 1**

```
Input:  numCourses = 4, prerequisites = [[1, 0], [2, 1], [3, 2]]
Output: true
```

Take 0, then 1, then 2, then 3.

**Example 2**

```
Input:  numCourses = 3, prerequisites = [[1, 0], [2, 1], [0, 2]]
Output: false
```

0 needs 2, 2 needs 1, and 1 needs 0: a cycle.

**Example 3**

```
Input:  numCourses = 5, prerequisites = []
Output: true
```

No prerequisites at all.

## My solution

```swift
// Write your solution here
```
