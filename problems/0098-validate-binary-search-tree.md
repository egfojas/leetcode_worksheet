# 98. Validate Binary Search Tree

**Difficulty:** Medium · **Topic:** Week 6: Trees (DFS & BFS) · [Back to roadmap](../README.md)

## Problem

You get the `root` of a binary tree. Return `true` if it is a valid binary search tree, which means for **every** node:

- every value in its left subtree is **strictly less** than the node's value,
- every value in its right subtree is **strictly greater** than the node's value,
- both subtrees are themselves valid binary search trees.

## Swift signature

```swift
func isValidBST(_ root: TreeNode?) -> Bool
```

Uses the shared `TreeNode` type from [problems/README.md](README.md#shared-types). Trees in the examples are written in level order, with `null` for a missing child.

## Constraints

- The tree has between `1` and `10^4` nodes.
- `-2^31 <= Node.val <= 2^31 - 1`

## Examples

**Example 1**

```
Input:  root = [10, 5, 15, 2, 7, 12, 20]
Output: true
```

**Example 2**

```
Input:  root = [10, 5, 15, 2, 12]
Output: false
```

`12` is in the left subtree of `10` but is bigger than `10`. Checking only parent and child isn't enough.

**Example 3**

```
Input:  root = [2, 2]
Output: false
```

Duplicates are not allowed.

**Example 4**

```
Input:  root = [0]
Output: true
```

## My solution

```swift
// Write your solution here
```
