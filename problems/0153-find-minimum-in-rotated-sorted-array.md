# 153. Find Minimum in Rotated Sorted Array

**Difficulty:** Medium · **Topic:** Week 4: Binary Search · [Back to roadmap](../README.md)

## Problem

You get an array `nums` of **unique** integers. It started out sorted in ascending order and was then rotated between 1 and `n` times. One rotation moves the last element to the front, so `[a0, a1, ..., a(n-1)]` becomes `[a(n-1), a0, a1, ..., a(n-2)]`. Rotating `n` times gives back the original order.

Return the smallest element. Your algorithm must run in O(log n) time.

## Swift signature

```swift
func findMin(_ nums: [Int]) -> Int
```

## Constraints

- `n == nums.length`
- `1 <= n <= 5000`
- `-5000 <= nums[i] <= 5000`
- All values are unique.
- `nums` is a sorted array rotated between 1 and `n` times.

## Examples

**Example 1**

```
Input:  nums = [6, 8, 9, 1, 3, 4]
Output: 1
```

**Example 2**

```
Input:  nums = [-5, 0, 7, 12]
Output: -5
```

Rotated `n` times, so it looks fully sorted.

**Example 3**

```
Input:  nums = [3, 2]
Output: 2
```

## My solution

```swift
// Write your solution here
```
