# 347. Top K Frequent Elements

**Difficulty:** Medium · **Topic:** Week 1: Arrays & Hashing · [Back to roadmap](../README.md)

## Problem

You get an integer array `nums` and an integer `k`. Return the `k` values that appear most often in `nums`. You may return them in any order.

The input is guaranteed to have a single correct answer (there is never a tie at the cutoff).

## Swift signature

```swift
func topKFrequent(_ nums: [Int], _ k: Int) -> [Int]
```

## Constraints

- `1 <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`
- `k` is between 1 and the number of distinct values in `nums`.
- The answer is unique.

## Examples

**Example 1**

```
Input:  nums = [3, 1, 3, 2, 1, 3, 1, 3], k = 2
Output: [3, 1]
```

`3` appears 4 times, `1` appears 3 times, `2` appears once.

**Example 2**

```
Input:  nums = [9], k = 1
Output: [9]
```

**Example 3**

```
Input:  nums = [4, -1, -1, 6], k = 1
Output: [-1]
```

## Follow-up

Can you do better than O(n log n) time, where n is the array length?

## My solution

```swift
// Write your solution here
```
