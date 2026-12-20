# 215. Kth Largest Element in an Array

**Difficulty:** Medium · **Topic:** Week 7: Tries & Heaps (Priority Queues) · [Back to roadmap](../README.md)

## Problem

You get an integer array `nums` and an integer `k`. Return the `k`th largest element by position in sorted order (not the `k`th largest **distinct** value).

Try to solve it without fully sorting the array.

## Swift signature

```swift
func findKthLargest(_ nums: [Int], _ k: Int) -> Int
```

## Constraints

- `1 <= k <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`

## Examples

**Example 1**

```
Input:  nums = [4, 9, 1, 7, 2], k = 2
Output: 7
```

Sorted descending: [9, 7, 4, 2, 1].

**Example 2**

```
Input:  nums = [5, 3, 8, 5, 5], k = 4
Output: 5
```

Sorted descending: [8, 5, 5, 5, 3]. Duplicates count separately.

**Example 3**

```
Input:  nums = [-1], k = 1
Output: -1
```

## My solution

```swift
// Write your solution here
```
