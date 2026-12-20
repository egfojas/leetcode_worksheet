# 3. Longest Substring Without Repeating Characters

**Difficulty:** Medium · **Topic:** Week 2: Two Pointers & Sliding Window · [Back to roadmap](../README.md)

## Problem

You get a string `s`. Return the length of the longest **substring** (a contiguous run of characters) that contains no character more than once.

## Swift signature

```swift
func lengthOfLongestSubstring(_ s: String) -> Int
```

## Constraints

- `0 <= s.length <= 5 * 10^4`
- `s` may contain English letters, digits, symbols and spaces.

## Examples

**Example 1**

```
Input:  s = "abcabcdb"
Output: 4
```

`"abcd"` (indices 3 to 6) has no repeats. Nothing longer does.

**Example 2**

```
Input:  s = "zzzz"
Output: 1
```

**Example 3**

```
Input:  s = ""
Output: 0
```

**Example 4**

```
Input:  s = "aa ba"
Output: 3
```

`"a b"` counts the space as a character. A subsequence that skips characters does not count.

## My solution

```swift
// Write your solution here
```
