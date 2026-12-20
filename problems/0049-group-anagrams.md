# 49. Group Anagrams

**Difficulty:** Medium · **Topic:** Week 1: Arrays & Hashing · [Back to roadmap](../README.md)

## Problem

You get an array of strings `strs`. Put the strings into groups so that two strings are in the same group exactly when they are anagrams of each other (same letters with the same counts, in any order). Return the list of groups. The groups, and the strings inside each group, can be in any order.

## Swift signature

```swift
func groupAnagrams(_ strs: [String]) -> [[String]]
```

## Constraints

- `1 <= strs.length <= 10^4`
- `0 <= strs[i].length <= 100`
- `strs[i]` contains only lowercase English letters.

## Examples

**Example 1**

```
Input:  strs = ["below", "state", "night", "elbow", "taste", "thing", "cat"]
Output: [["below", "elbow"], ["state", "taste"], ["night", "thing"], ["cat"]]
```

**Example 2**

```
Input:  strs = [""]
Output: [[""]]
```

An empty string forms its own group.

**Example 3**

```
Input:  strs = ["ab", "ba", "abc"]
Output: [["ab", "ba"], ["abc"]]
```

## My solution

```swift
// Write your solution here
```
