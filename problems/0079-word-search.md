# 79. Word Search

**Difficulty:** Medium · **Topic:** Week 8: Backtracking · [Back to roadmap](../README.md)

## Problem

You get an `m x n` grid of letters `board` and a string `word`. Return `true` if `word` can be spelled by a path of cells where each next cell is directly up, down, left or right of the previous one. A cell can be used at most once in the same path.

## Swift signature

```swift
func exist(_ board: [[Character]], _ word: String) -> Bool
```

## Constraints

- `m == board.length`, `n == board[i].length`
- `1 <= m, n <= 6`
- `1 <= word.length <= 15`
- `board` and `word` contain only uppercase and lowercase English letters.

## Examples

**Example 1**

```
Input:  board = [["C", "A", "R"], ["D", "T", "S"], ["O", "G", "E"]], word = "CATS"
Output: true
```

C(0,0) → A(0,1) → T(1,1) → S(1,2).

**Example 2**

```
Input:  board = [["C", "A", "R"], ["D", "T", "S"], ["O", "G", "E"]], word = "DOGE"
Output: true
```

D(1,0) → O(2,0) → G(2,1) → E(2,2).

**Example 3**

```
Input:  board = [["C", "A", "R"], ["D", "T", "S"], ["O", "G", "E"]], word = "CT"
Output: false
```

Diagonal moves aren't allowed, so C can't reach T.

**Example 4**

```
Input:  board = [["C", "A", "R"], ["D", "T", "S"], ["O", "G", "E"]], word = "CAC"
Output: false
```

There is only one `A`, and a cell can't be reused.

## Follow-up

Can you prune the search so it stays fast on bigger boards?

## My solution

```swift
// Write your solution here
```
