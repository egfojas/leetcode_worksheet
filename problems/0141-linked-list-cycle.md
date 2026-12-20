# 141. Linked List Cycle

**Difficulty:** Easy · **Topic:** Week 5: Linked Lists · [Back to roadmap](../README.md)

## Problem

You get the `head` of a linked list. Return `true` if the list contains a cycle, meaning that by following `next` pointers you can reach some node a second time. Otherwise return `false`.

In the examples, `pos` is the index of the node that the tail's `next` points back to (`-1` means the tail points to `nil`). Your function does **not** receive `pos`; it only exists to describe the test input.

## Swift signature

```swift
func hasCycle(_ head: ListNode?) -> Bool
```

Uses the shared `ListNode` type from [problems/README.md](README.md#shared-types). Linked lists in the examples are written as arrays from head to tail.

## Constraints

- The list has between `0` and `10^4` nodes.
- `-10^5 <= Node.val <= 10^5`
- `pos` is `-1` or a valid index in the list.

## Examples

**Example 1**

```
Input:  head = [2, 7, 0, 4], pos = 1
Output: true
```

The tail (`4`) links back to the node at index 1 (`7`).

**Example 2**

```
Input:  head = [6], pos = 0
Output: true
```

A single node that points to itself.

**Example 3**

```
Input:  head = [1, 2], pos = -1
Output: false
```

## Follow-up

Can you solve it with O(1) extra memory?

## My solution

```swift
// Write your solution here
```
