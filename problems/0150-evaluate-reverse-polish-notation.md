# 150. Evaluate Reverse Polish Notation

**Difficulty:** Medium · **Topic:** Week 3: Stacks & Prefix Sums · [Back to roadmap](../README.md)

## Problem

You get an array of strings `tokens` that spells out an arithmetic expression in Reverse Polish Notation (postfix): each operator comes after its two operands. Evaluate it and return the integer result.

- The operators are `+`, `-`, `*` and `/`.
- Every operand is an integer, or the result of a previous sub-expression.
- Division between two integers **truncates toward zero** (so `-7 / 2` is `-3`).
- There is never a division by zero.
- The expression is always valid, and every intermediate result fits in a 32-bit signed integer.

## Swift signature

```swift
func evalRPN(_ tokens: [String]) -> Int
```

## Constraints

- `1 <= tokens.length <= 10^4`
- Each token is an operator (`+`, `-`, `*`, `/`) or an integer in `[-200, 200]`.

## Examples

**Example 1**

```
Input:  tokens = ["3", "4", "+", "2", "*"]
Output: 14
```

`(3 + 4) * 2 = 14`.

**Example 2**

```
Input:  tokens = ["5", "12", "-", "2", "/"]
Output: -3
```

`(5 - 12) / 2 = -7 / 2`, which truncates to `-3`.

**Example 3**

```
Input:  tokens = ["6", "10", "1", "2", "+", "/", "5", "*", "+", "10", "-"]
Output: 11
```

`6 + (10 / (1 + 2)) * 5 - 10`: `10 / 3 = 3`, `3 * 5 = 15`, `6 + 15 = 21`, `21 - 10 = 11`.

**Example 4**

```
Input:  tokens = ["42"]
Output: 42
```

## My solution

```swift
// Write your solution here
```
