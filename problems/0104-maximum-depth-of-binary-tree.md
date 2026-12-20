# 104. Maximum Depth of Binary Tree

**Difficulty:** Easy · **Topic:** Week 6: Trees (DFS & BFS) · [Back to roadmap](../README.md)

## Problem

You get the `root` of a binary tree. Return its maximum depth: the number of nodes on the longest path from the root down to a leaf.

## Swift signature

```swift
func maxDepth(_ root: TreeNode?) -> Int
```

Uses the shared `TreeNode` type from [problems/README.md](README.md#shared-types). Trees in the examples are written in level order, with `null` for a missing child.

## Constraints

- The tree has between `0` and `10^4` nodes.
- `-100 <= Node.val <= 100`

## Examples

**Example 1**

```
Input:  root = [4, 2, 6, null, null, 5, 7, null, null, null, 8]
Output: 4
```

The longest path is 4 → 6 → 7 → 8.

**Example 2**

```
Input:  root = [1, null, 2]
Output: 2
```

**Example 3**

```
Input:  root = []
Output: 0
```

## My solution

```swift
// Write your solution here
```
