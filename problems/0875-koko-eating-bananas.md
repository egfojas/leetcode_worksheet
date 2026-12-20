# 875. Koko Eating Bananas

**Difficulty:** Medium · **Topic:** Week 4: Binary Search · [Back to roadmap](../README.md)

## Problem

There are `n` piles of bananas; pile `i` holds `piles[i]` bananas. Koko has `h` hours before the guards come back. She picks a fixed eating speed `k` (bananas per hour). Every hour she chooses one pile and eats `k` bananas from it. If that pile has fewer than `k` left, she eats all of it and does nothing else for the rest of that hour.

Return the **smallest whole number** `k` that lets her finish every pile within `h` hours.

## Swift signature

```swift
func minEatingSpeed(_ piles: [Int], _ h: Int) -> Int
```

## Constraints

- `1 <= piles.length <= 10^4`
- `piles.length <= h <= 10^9`
- `1 <= piles[i] <= 10^9`

## Examples

**Example 1**

```
Input:  piles = [5, 7, 9, 10], h = 8
Output: 5
```

At speed 5 the piles take 1 + 2 + 2 + 2 = 7 hours. At speed 4 they take 2 + 2 + 2 + 3 = 9 hours, which is too many.

**Example 2**

```
Input:  piles = [5, 7, 9, 10], h = 4
Output: 10
```

With one hour per pile, she must finish the biggest pile in one hour.

**Example 3**

```
Input:  piles = [6], h = 3
Output: 2
```

## My solution

```swift
// Write your solution here
```
