# 739. Daily Temperatures

**Difficulty:** Medium · **Topic:** Week 3: Stacks & Prefix Sums · [Back to roadmap](../README.md)

## Problem

You get an array `temperatures` of daily temperatures. Return an array `answer` of the same length where `answer[i]` is how many days after day `i` you must wait to see a **strictly warmer** temperature. If no warmer day comes later, `answer[i]` is `0`.

## Swift signature

```swift
func dailyTemperatures(_ temperatures: [Int]) -> [Int]
```

## Constraints

- `1 <= temperatures.length <= 10^5`
- `30 <= temperatures[i] <= 100`

## Examples

**Example 1**

```
Input:  temperatures = [55, 60, 58, 70, 72, 65]
Output: [1, 2, 1, 1, 0, 0]
```

Day 1 (60) waits until day 3 (70), which is 2 days later.

**Example 2**

```
Input:  temperatures = [40, 40, 40]
Output: [0, 0, 0]
```

Equal temperatures don't count as warmer.

**Example 3**

```
Input:  temperatures = [30, 31, 32, 33]
Output: [1, 1, 1, 0]
```

## My solution

```swift
// Write your solution here
```
