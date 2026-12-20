# 235. Lowest Common Ancestor of a Binary Search Tree

**Difficulty:** Medium · **Topic:** Week 6: Trees (DFS & BFS) · [Back to roadmap](../README.md)

## Problem

You get the `root` of a binary search tree and two of its nodes, `p` and `q`. Return their lowest common ancestor: the deepest node that has both `p` and `q` in its subtree. A node counts as being in its own subtree, so a node can be the ancestor of itself.

## Swift signature

```swift
func lowestCommonAncestor(_ root: TreeNode?, _ p: TreeNode?, _ q: TreeNode?) -> TreeNode?
```

Uses the shared `TreeNode` type from [problems/README.md](README.md#shared-types). Trees in the examples are written in level order, with `null` for a missing child.

## Constraints

- The tree has between `2` and `10^5` nodes.
- `-10^9 <= Node.val <= 10^9`
- All values are unique.
- `p != q`
- `p` and `q` both exist in the tree.

## Examples

**Example 1**

```
Input:  root = [6, 3, 9, 1, 4, 7, 10, null, null, null, null, null, 8], p = 3, q = 8
Output: 6
```

`3` and `8` sit on opposite sides of `6`.

**Example 2**

```
Input:  root = [6, 3, 9, 1, 4, 7, 10, null, null, null, null, null, 8], p = 3, q = 4
Output: 3
```

`3` is an ancestor of `4`, and a node counts as its own ancestor.

**Example 3**

```
Input:  root = [6, 3, 9, 1, 4, 7, 10, null, null, null, null, null, 8], p = 8, q = 10
Output: 9
```

## Notes

In the examples `p`, `q` and the output are written as node values; in code they are references to nodes.

## My solution

```swift
// Write your solution here
```
