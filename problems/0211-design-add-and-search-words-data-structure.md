# 211. Design Add and Search Words Data Structure

**Difficulty:** Medium · **Topic:** Week 7: Tries & Heaps (Priority Queues) · [Back to roadmap](../README.md)

## Problem

Build a structure that stores words and can check whether a pattern matches any stored word.

- `init()` creates an empty dictionary.
- `addWord(word)` stores `word`.
- `search(word)` returns `true` if some stored word matches `word`, otherwise `false`. The pattern may contain `.` characters, and each `.` matches exactly one letter of any kind. A match must have the same length as the pattern.

## Swift signature

```swift
class WordDictionary {
    init()
    func addWord(_ word: String)
    func search(_ word: String) -> Bool
}
```

## Constraints

- `1 <= word.length <= 25`
- `word` in `addWord` contains only lowercase English letters.
- `word` in `search` contains lowercase English letters or `.`.
- A search pattern contains at most 2 dots.
- At most `10^4` calls in total.

## Examples

```swift
let dict = WordDictionary()
dict.addWord("cat")
dict.addWord("cot")
dict.addWord("dog")
dict.search("c.t")   // true
dict.search("..g")   // true
dict.search("ca")    // false
dict.search("d.t")   // false
dict.search("cats")  // false
```

`"ca"` and `"cats"` fail because a match must be the same length as a stored word.

## My solution

```swift
// Write your solution here
```
