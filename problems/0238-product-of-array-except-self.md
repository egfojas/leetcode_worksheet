# 238. Product of Array Except Self

**Difficulty:** Medium · **Topic:** Week 3: Stacks & Prefix Sums · [Back to roadmap](../README.md)

## Problem

You get an integer array `nums`. Return an array `answer` where `answer[i]` is the product of every element of `nums` **except** `nums[i]`.

You must not use division, and your algorithm must run in O(n) time. Every prefix and suffix product fits in a 32-bit integer.

## Swift signature

```swift
func productExceptSelf(_ nums: [Int]) -> [Int]
```

## Constraints

- `2 <= nums.length <= 10^5`
- `-30 <= nums[i] <= 30`
- Any prefix or suffix product fits in a 32-bit integer.

## Examples

**Example 1**

```
Input:  nums = [1, 2, 3, 5]
Output: [30, 15, 10, 6]
```

For index 0: 2 × 3 × 5 = 30.

**Example 2**

```
Input:  nums = [3, 0, -2]
Output: [0, -6, 0]
```

Only the position holding the zero gets a non-zero product.

**Example 3**

```
Input:  nums = [0, 4, 0]
Output: [0, 0, 0]
```

Two zeros make every product zero.

## Follow-up

Can you use only O(1) extra space? The output array doesn't count.

## My solution

```swift
// Write your solution here
```
