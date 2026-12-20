# 242. Valid Anagram

**Difficulty:** Easy · **Topic:** Week 1: Arrays & Hashing · [Back to roadmap](../README.md)

## Problem

You get two strings `s` and `t`. Return `true` if `t` can be formed by rearranging all of the letters of `s`, using each letter exactly as many times as it appears in `s`. Otherwise return `false`.

## Swift signature

```swift
func isAnagram(_ s: String, _ t: String) -> Bool
```

## Constraints

- `1 <= s.length, t.length <= 5 * 10^4`
- `s` and `t` contain only lowercase English letters.

## Examples

**Example 1**

```
Input:  s = "listen", t = "silent"
Output: true
```

Both strings use one each of l, i, s, t, e, n.

**Example 2**

```
Input:  s = "apple", t = "aplee"
Output: false
```

`s` has two `p`s but `t` has only one.

**Example 3**

```
Input:  s = "ab", t = "abb"
Output: false
```

Different lengths can never be anagrams.

## Follow-up

What would change if the strings could contain any Unicode characters?

## My solution

```swift
// Write your solution here
```
