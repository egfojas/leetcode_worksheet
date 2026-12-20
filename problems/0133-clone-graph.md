# 133. Clone Graph

**Difficulty:** Medium · **Topic:** Week 9: Graphs (DFS, BFS & Topological Sort) · [Back to roadmap](../README.md)

## Problem

You get a reference to one node of a **connected, undirected** graph. Each node has an integer `val` and a list of its `neighbors`. Return a **deep copy** of the whole graph: brand-new nodes with the same values and the same connections, with no references back to the original nodes.

Test format: nodes are numbered from 1, and node `i` has `val = i`. The graph is written as an adjacency list, where entry `i - 1` lists the neighbours of node `i`. The node you are given is always node 1 (if the graph is non-empty).

## Swift signature

```swift
class Node {
    var val: Int
    var neighbors: [Node?]
}

func cloneGraph(_ node: Node?) -> Node?
```

## Constraints

- The graph has between `0` and `100` nodes.
- `1 <= Node.val <= 100`, and every value is unique.
- There are no repeated edges and no self-loops.
- The graph is connected, so every node is reachable from the given one.

## Examples

**Example 1**

```
Input:  adjList = [[2, 3], [1, 3], [1, 2]]
Output: [[2, 3], [1, 3], [1, 2]]
```

A triangle: every node links to the other two. The copy has the same shape.

**Example 2**

```
Input:  adjList = [[]]
Output: [[]]
```

One node with no neighbours.

**Example 3**

```
Input:  adjList = []
Output: []
```

An empty graph; return `nil`.

## My solution

```swift
// Write your solution here
```
