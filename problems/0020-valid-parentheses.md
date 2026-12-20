# 20. Valid Parentheses

**Difficulty:** Easy · **Topic:** Week 3: Stacks & Prefix Sums · [Back to roadmap](../README.md)

## Problem

You get a string `s` made only of the characters `(`, `)`, `{`, `}`, `[` and `]`. Return `true` if the brackets are balanced, which means:

1. Every opening bracket is closed by a bracket of the same type.
2. Brackets close in the right order (the most recently opened one closes first).
3. Every closing bracket has a matching opening bracket before it.

## Swift signature

```swift
func isValid(_ s: String) -> Bool
```

## Constraints

- `1 <= s.length <= 10^4`
- `s` contains only `()[]{}`.

## Examples

**Example 1**

```
Input:  s = "{[()]}()"
Output: true
```

**Example 2**

```
Input:  s = "([)]"
Output: false
```

The `[` is closed by `)` before its own `]`.

**Example 3**

```
Input:  s = "()("
Output: false
```

The last `(` is never closed.

**Example 4**

```
Input:  s = "]"
Output: false
```

## My solution

```swift
// Write your solution here
```
