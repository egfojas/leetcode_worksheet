# 703. Kth Largest Element in a Stream

**Difficulty:** Easy · **Topic:** Week 7: Tries & Heaps (Priority Queues) · [Back to roadmap](../README.md)

## Problem

Build a class that tracks the `k`th largest value in a growing stream of numbers. "`k`th largest" means by position in sorted order, so duplicates count separately (in `[5, 5, 3]` the 2nd largest is `5`).

- `init(k, nums)` sets `k` and starts the stream with the values in `nums`.
- `add(val)` adds `val` to the stream and returns the current `k`th largest value.

## Swift signature

```swift
class KthLargest {
    init(_ k: Int, _ nums: [Int])
    func add(_ val: Int) -> Int
}
```

## Constraints

- `1 <= k <= 10^4`
- `0 <= nums.length <= 10^4`
- `-10^4 <= nums[i], val <= 10^4`
- At most `10^4` calls to `add`.
- Whenever `add` returns, the stream holds at least `k` values.

## Examples

```swift
let tracker = KthLargest(3, [5, 1, 8])
tracker.add(3)   // 3
tracker.add(10)  // 5
tracker.add(6)   // 6
tracker.add(2)   // 6
tracker.add(9)   // 8
tracker.add(8)   // 8
```

After `add(3)` the stream is [5, 1, 8, 3], whose 3rd largest is 3. After `add(10)` the top three are 10, 8, 5. The last call adds a second 8, so the top three are 10, 9, 8 and the answer stays 8.

## My solution

```swift
// Write your solution here
```
