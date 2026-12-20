# 21. Merge Two Sorted Lists

**Difficulty:** Easy · **Topic:** Week 5: Linked Lists · [Back to roadmap](../README.md)

## Problem

You get the heads of two linked lists, `list1` and `list2`, each sorted in non-decreasing order. Merge them into one sorted list by relinking the existing nodes (not by creating new ones), and return the head of the merged list.

## Swift signature

```swift
func mergeTwoLists(_ list1: ListNode?, _ list2: ListNode?) -> ListNode?
```

Uses the shared `ListNode` type from [problems/README.md](README.md#shared-types). Linked lists in the examples are written as arrays from head to tail.

## Constraints

- Each list has between `0` and `50` nodes.
- `-100 <= Node.val <= 100`
- Both lists are sorted in non-decreasing order.

## Examples

**Example 1**

```
Input:  list1 = [2, 3, 9], list2 = [0, 3, 6]
Output: [0, 2, 3, 3, 6, 9]
```

**Example 2**

```
Input:  list1 = [], list2 = []
Output: []
```

**Example 3**

```
Input:  list1 = [], list2 = [-4]
Output: [-4]
```

## My solution

```swift
// Write your solution here
```
