# 19. Remove Nth Node From End of List

**Difficulty:** Medium · **Topic:** Week 5: Linked Lists · [Back to roadmap](../README.md)

## Problem

You get the `head` of a linked list and an integer `n`. Remove the `n`th node counting from the **end** of the list (`n = 1` is the last node) and return the head of the resulting list.

## Swift signature

```swift
func removeNthFromEnd(_ head: ListNode?, _ n: Int) -> ListNode?
```

Uses the shared `ListNode` type from [problems/README.md](README.md#shared-types). Linked lists in the examples are written as arrays from head to tail.

## Constraints

- The list has `sz` nodes, `1 <= sz <= 30`.
- `0 <= Node.val <= 100`
- `1 <= n <= sz`

## Examples

**Example 1**

```
Input:  head = [4, 8, 15, 16, 23, 42], n = 3
Output: [4, 8, 15, 23, 42]
```

The 3rd node from the end is `16`.

**Example 2**

```
Input:  head = [3], n = 1
Output: []
```

**Example 3**

```
Input:  head = [5, 9], n = 2
Output: [9]
```

Removing the head is allowed.

## Follow-up

Can you do it in a single pass?

## My solution

```swift
// Write your solution here
```
