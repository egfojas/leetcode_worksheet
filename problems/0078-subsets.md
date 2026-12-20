# 78. Subsets

**Difficulty:** Medium · **Topic:** Week 8: Backtracking · [Back to roadmap](../README.md)

## Problem

You get an array `nums` of **distinct** integers. Return every possible subset (the power set), including the empty set and `nums` itself. No subset may appear twice. The subsets, and the values inside each one, may be in any order.

## Swift signature

```swift
func subsets(_ nums: [Int]) -> [[Int]]
```

## Constraints

- `1 <= nums.length <= 10`
- `-10 <= nums[i] <= 10`
- All values in `nums` are unique.

## Examples

**Example 1**

```
Input:  nums = [4, 7]
Output: [[], [4], [7], [4, 7]]
```

**Example 2**

```
Input:  nums = [-1]
Output: [[], [-1]]
```

**Example 3**

```
Input:  nums = [1, 2, 3]
Output: [[], [1], [2], [3], [1, 2], [1, 3], [2, 3], [1, 2, 3]]
```

There are 2^3 = 8 subsets.

## My solution

```swift
// Write your solution here
```
