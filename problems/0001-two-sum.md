# 1. Two Sum

**Difficulty:** Easy · **Topic:** Week 1: Arrays & Hashing · [Back to roadmap](../README.md)

## Problem

You get an array of integers `nums` and an integer `target`. Find the two **different positions** `i` and `j` whose values add up to `target`, and return `[i, j]`. You may return the two indices in either order. You can't use the same position twice.

Every input has **exactly one** valid answer.

## Swift signature

```swift
func twoSum(_ nums: [Int], _ target: Int) -> [Int]
```

## Constraints

- `2 <= nums.length <= 10^4`
- `-10^9 <= nums[i] <= 10^9`
- `-10^9 <= target <= 10^9`
- Exactly one valid pair exists.

## Examples

**Example 1**

```
Input:  nums = [8, 4, 1, 6], target = 10
Output: [1, 3]
```

`nums[1] + nums[3] = 4 + 6 = 10`.

**Example 2**

```
Input:  nums = [5, 5, 2], target = 10
Output: [0, 1]
```

The two `5`s are at different positions, so using both is allowed.

**Example 3**

```
Input:  nums = [-2, 7, 9], target = 7
Output: [0, 2]
```

## Follow-up

Can you beat O(n^2) time?

## Notes

Hint for checking your answer: any order of the two indices is accepted.

## My solution

```swift
// Write your solution here
```
