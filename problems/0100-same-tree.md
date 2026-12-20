# 100. Same Tree

**Difficulty:** Easy · **Topic:** Week 6: Trees (DFS & BFS) · [Back to roadmap](../README.md)

## Problem

You get the roots of two binary trees, `p` and `q`. Return `true` if they are identical: same shape, and the same value in every corresponding node. Otherwise return `false`.

## Swift signature

```swift
func isSameTree(_ p: TreeNode?, _ q: TreeNode?) -> Bool
```

Uses the shared `TreeNode` type from [problems/README.md](README.md#shared-types). Trees in the examples are written in level order, with `null` for a missing child.

## Constraints

- Each tree has between `0` and `100` nodes.
- `-10^4 <= Node.val <= 10^4`

## Examples

**Example 1**

```
Input:  p = [3, 1, 5], q = [3, 1, 5]
Output: true
```

**Example 2**

```
Input:  p = [1, 2], q = [1, null, 2]
Output: false
```

Same values, but `2` is a left child in one tree and a right child in the other.

**Example 3**

```
Input:  p = [4, 7, 9], q = [4, 9, 7]
Output: false
```

## My solution

```swift
// Write your solution here
```
