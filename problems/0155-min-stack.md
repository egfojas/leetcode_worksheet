# 155. Min Stack

**Difficulty:** Medium · **Topic:** Week 3: Stacks & Prefix Sums · [Back to roadmap](../README.md)

## Problem

Build a stack that, besides the usual operations, can report its smallest element at any time.

- `init()` creates an empty stack.
- `push(val)` puts `val` on top.
- `pop()` removes the top element.
- `top()` returns the top element without removing it.
- `getMin()` returns the smallest element currently in the stack.

Every operation must run in **O(1)** time.

## Swift signature

```swift
class MinStack {
    init()
    func push(_ val: Int)
    func pop()
    func top() -> Int
    func getMin() -> Int
}
```

## Constraints

- `-2^31 <= val <= 2^31 - 1`
- `pop`, `top` and `getMin` are only called when the stack is not empty.
- At most `3 * 10^4` calls in total.

## Examples

```swift
let stack = MinStack()
stack.push(4)
stack.push(-1)
stack.push(7)
stack.getMin()  // -1
stack.pop()
stack.top()     // -1
stack.pop()
stack.getMin()  // 4
stack.push(4)
stack.pop()
stack.getMin()  // 4
```

After popping `-1`, the minimum goes back to `4`. Pushing and popping a second `4` must not lose the first one, so watch out for duplicate minimums.

## My solution

```swift
// Write your solution here
```
