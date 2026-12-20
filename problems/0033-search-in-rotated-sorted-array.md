# 33. Search in Rotated Sorted Array

**Difficulty:** Medium · **Topic:** Week 4: Binary Search · [Back to roadmap](../README.md)

## Problem

You get an array `nums` of **distinct** integers that was sorted in ascending order and then possibly rotated at some unknown pivot `k` (so it looks like `[nums[k], ..., nums[n-1], nums[0], ..., nums[k-1]]`). Given an integer `target`, return its index in `nums`, or `-1` if it isn't there.

Your algorithm must run in O(log n) time.

## Swift signature

```swift
func search(_ nums: [Int], _ target: Int) -> Int
```

## Constraints

- `1 <= nums.length <= 5000`
- `-10^4 <= nums[i], target <= 10^4`
- All values in `nums` are unique.
- `nums` is an ascending array that may have been rotated.

## Examples

**Example 1**

```
Input:  nums = [15, 18, 22, 3, 7, 9, 12], target = 9
Output: 5
```

**Example 2**

```
Input:  nums = [15, 18, 22, 3, 7, 9, 12], target = 10
Output: -1
```

**Example 3**

```
Input:  nums = [15, 18, 22, 3, 7, 9, 12], target = 18
Output: 1
```

**Example 4**

```
Input:  nums = [2], target = 5
Output: -1
```

## My solution

```swift
// Write your solution here
```
