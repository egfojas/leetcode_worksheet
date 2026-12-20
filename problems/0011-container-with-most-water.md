# 11. Container With Most Water

**Difficulty:** Medium · **Topic:** Week 2: Two Pointers & Sliding Window · [Back to roadmap](../README.md)

## Problem

You get an array `height` of length `n`. Picture `n` vertical walls standing on the x-axis: wall `i` is at `x = i` and is `height[i]` tall. Choose any two walls; together with the x-axis they form a container. The water it holds is `(distance between the walls) × (height of the shorter wall)`.

Return the largest amount of water any pair of walls can hold. You can't tilt the container.

## Swift signature

```swift
func maxArea(_ height: [Int]) -> Int
```

## Constraints

- `n == height.length`
- `2 <= n <= 10^5`
- `0 <= height[i] <= 10^4`

## Examples

**Example 1**

```
Input:  height = [2, 6, 3, 8, 1, 7]
Output: 24
```

Walls at index 1 (height 6) and index 5 (height 7): `min(6, 7) × (5 − 1) = 24`.

**Example 2**

```
Input:  height = [3, 3]
Output: 3
```

**Example 3**

```
Input:  height = [0, 5]
Output: 0
```

## My solution

```swift
// Write your solution here
```
