# 208. Implement Trie (Prefix Tree)

**Difficulty:** Medium · **Topic:** Week 7: Tries & Heaps (Priority Queues) · [Back to roadmap](../README.md)

## Problem

Build a trie (prefix tree), a tree that stores strings so you can quickly look up words and prefixes.

- `init()` creates an empty trie.
- `insert(word)` adds `word` to the trie.
- `search(word)` returns `true` if `word` was inserted earlier (as a whole word), otherwise `false`.
- `startsWith(prefix)` returns `true` if some inserted word begins with `prefix`, otherwise `false`.

## Swift signature

```swift
class Trie {
    init()
    func insert(_ word: String)
    func search(_ word: String) -> Bool
    func startsWith(_ prefix: String) -> Bool
}
```

## Constraints

- `1 <= word.length, prefix.length <= 2000`
- `word` and `prefix` contain only lowercase English letters.
- At most `3 * 10^4` calls in total.

## Examples

```swift
let trie = Trie()
trie.insert("swift")
trie.search("swift")       // true
trie.search("swi")         // false
trie.startsWith("swi")     // true
trie.insert("swi")
trie.search("swi")         // true
trie.startsWith("swifty")  // false
trie.startsWith("x")       // false
```

`"swi"` is only a prefix until it is inserted as a word of its own.

## My solution

```swift
// Write your solution here
```
