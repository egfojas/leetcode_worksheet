# 55. Jump Game

**Difficulty:** Medium · **Topic:** Week 11: 2D Dynamic Programming & Greedy · [Back to roadmap](../README.md)

## Problem

You start at index `0` of the array `nums`. The value `nums[i]` is the **maximum** number of positions you may jump forward from index `i` (you may jump fewer). Return `true` if you can reach the last index, otherwise `false`.

## Swift signature

```swift
func canJump(_ nums: [Int]) -> Bool
```

## Constraints

- `1 <= nums.length <= 10^4`
- `0 <= nums[i] <= 10^5`

## Examples

**Example 1**

```
Input:  nums = [1, 3, 0, 0, 2]
Output: true
```

Jump 1 to index 1, then 3 to the last index.

**Example 2**

```
Input:  nums = [2, 1, 1, 0, 4]
Output: false
```

Every route lands on index 3, whose 0 traps you.

**Example 3**

```
Input:  nums = [0]
Output: true
```

You start on the last index already.

## My solution

```swift
// Write your solution here
```
