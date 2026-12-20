# 1046. Last Stone Weight

**Difficulty:** Easy · **Topic:** Week 7: Tries & Heaps (Priority Queues) · [Back to roadmap](../README.md)

## Problem

You get an array `stones` of stone weights. Repeatedly take the two heaviest stones, with weights `x <= y`, and smash them together:

- If `x == y`, both stones are destroyed.
- If `x != y`, the stone of weight `x` is destroyed and the other stone now weighs `y - x`.

Stop when at most one stone is left. Return the weight of the remaining stone, or `0` if none is left.

## Swift signature

```swift
func lastStoneWeight(_ stones: [Int]) -> Int
```

## Constraints

- `1 <= stones.length <= 30`
- `1 <= stones[i] <= 1000`

## Examples

**Example 1**

```
Input:  stones = [3, 10, 2, 8, 4]
Output: 1
```

Smash 10 and 8 → 2, leaving [3, 2, 4, 2]. Smash 4 and 3 → 1, leaving [2, 1, 2]. Smash 2 and 2 → nothing, leaving [1].

**Example 2**

```
Input:  stones = [6, 6]
Output: 0
```

Smash 6 and 6 → nothing, leaving [].

**Example 3**

```
Input:  stones = [9]
Output: 9
```

## My solution

```swift
// Write your solution here
```
