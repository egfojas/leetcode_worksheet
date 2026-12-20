# 167. Two Sum II - Input Array Is Sorted

**Difficulty:** Medium · **Topic:** Week 2: Two Pointers & Sliding Window · [Back to roadmap](../README.md)

## Problem

You get an array `numbers` that is sorted in non-decreasing order, and an integer `target`. Find the two numbers at different positions that add up to `target`. Return their positions as a two-element array `[index1, index2]` using **1-based** indexing, with `index1 < index2`.

Exactly one answer exists. Your solution must use only constant extra space.

## Swift signature

```swift
func twoSum(_ numbers: [Int], _ target: Int) -> [Int]
```

## Constraints

- `2 <= numbers.length <= 3 * 10^4`
- `-1000 <= numbers[i] <= 1000`
- `numbers` is sorted in non-decreasing order.
- `-1000 <= target <= 1000`
- Exactly one solution exists.

## Examples

**Example 1**

```
Input:  numbers = [1, 3, 5, 8, 12], target = 11
Output: [2, 4]
```

`3 + 8 = 11`, at 1-based positions 2 and 4.

**Example 2**

```
Input:  numbers = [-4, 0, 4], target = 0
Output: [1, 3]
```

**Example 3**

```
Input:  numbers = [2, 2, 7], target = 4
Output: [1, 2]
```

## My solution

```swift
// Write your solution here
```
