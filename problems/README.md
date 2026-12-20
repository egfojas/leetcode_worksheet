# Problem specs

One file per problem in the [roadmap](../README.md). Each spec has the task in plain words, a Swift signature, the constraints, worked examples, and an empty **My solution** block to fill in.

The problem statements are written in our own words and the examples are original. They describe the same behavior, inputs and limits as the well-known versions of these problems, so a solution that passes these examples should pass there too.

## Reading the examples

- Arrays and strings use Swift-like literals: `[1, 2, 3]`, `"abc"`.
- Linked lists are written as an array from head to tail. `[]` is an empty list (`nil`).
- Binary trees are written in level order, top to bottom and left to right, with `null` for a missing child. Trailing `null`s are dropped. For example `[4, 2, 6, null, 3]` is:

  ```
      4
     / \
    2   6
     \
      3
  ```
- Design problems (Min Stack, Trie, Word Dictionary, Kth Largest in a Stream) show a short sequence of calls, with each expected return value in a `//` comment.

## Shared types

```swift
public class ListNode {
    public var val: Int
    public var next: ListNode?
    public init(_ val: Int, _ next: ListNode? = nil) {
        self.val = val
        self.next = next
    }
}

public class TreeNode {
    public var val: Int
    public var left: TreeNode?
    public var right: TreeNode?
    public init(_ val: Int, _ left: TreeNode? = nil, _ right: TreeNode? = nil) {
        self.val = val
        self.left = left
        self.right = right
    }
}
```
