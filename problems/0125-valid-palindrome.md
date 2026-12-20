# 125. Valid Palindrome

**Difficulty:** Easy · **Topic:** Week 2: Two Pointers & Sliding Window · [Back to roadmap](../README.md)

## Problem

You get a string `s`. First, turn every uppercase letter into lowercase and throw away every character that isn't a letter or a digit. Return `true` if what's left reads the same forwards and backwards, otherwise `false`.

An empty result counts as a palindrome.

## Swift signature

```swift
func isPalindrome(_ s: String) -> Bool
```

## Constraints

- `1 <= s.length <= 2 * 10^5`
- `s` contains only printable ASCII characters.

## Examples

**Example 1**

```
Input:  s = "Was it a car, or a cat I saw?"
Output: true
```

After cleaning it becomes `"wasitacaroracatisaw"`, which is a palindrome.

**Example 2**

```
Input:  s = "Hello"
Output: false
```

After cleaning it becomes `"hello"`.

**Example 3**

```
Input:  s = " .,! "
Output: true
```

Nothing is left after cleaning, and an empty string is a palindrome.

**Example 4**

```
Input:  s = "1a2"
Output: false
```

Digits are kept, so this becomes `"1a2"`.

## My solution

```swift
// Write your solution here
```
