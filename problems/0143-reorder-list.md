# 143. Reorder List

**Difficulty:** Medium · **Topic:** Week 5: Linked Lists · [Back to roadmap](../README.md)

## Problem

You get the `head` of a singly linked list `L0 → L1 → … → Ln-1 → Ln`. Rearrange it in place into:

`L0 → Ln → L1 → Ln-1 → L2 → Ln-2 → …`

You must relink the nodes; don't change any node's value. The function returns nothing.

## Swift signature

```swift
func reorderList(_ head: ListNode?)
```

Uses the shared `ListNode` type from [problems/README.md](README.md#shared-types). Linked lists in the examples are written as arrays from head to tail.

## Constraints

- The list has between `1` and `5 * 10^4` nodes.
- `1 <= Node.val <= 1000`

## Examples

**Example 1**

```
Input:  head = [10, 20, 30, 40, 50]
Output: [10, 50, 20, 40, 30]
```

Output is the list after the call.

**Example 2**

```
Input:  head = [1, 2, 3, 4, 5, 6]
Output: [1, 6, 2, 5, 3, 4]
```

**Example 3**

```
Input:  head = [7]
Output: [7]
```

## My solution

```swift
// Write your solution here
```
