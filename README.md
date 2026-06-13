KnightL on a Chessboard
Problem Statement

A KnightL is a chess piece that moves in an L-shape using custom step sizes (a, b). From any position (x, y), it can move:

a squares in one direction and b squares in the perpendicular direction, or
b squares in one direction and a squares in the perpendicular direction.

Given an n × n chessboard, determine the minimum number of moves required for the KnightL to travel from the top-left corner (0, 0) to the bottom-right corner (n-1, n-1) for every possible pair (a, b) where 1 ≤ a, b < n.

If the destination cannot be reached, output -1.

Approach

The chessboard can be viewed as a graph where:

Each cell represents a node.
Each valid KnightL move represents an edge.

For every (a, b) pair:

Generate all 8 possible moves:
(±a, ±b)
(±b, ±a)
Perform Breadth-First Search (BFS) starting from (0, 0).
Find the shortest distance to (n-1, n-1).
If the destination is unreachable, return -1.

Since BFS explores positions level by level, it always finds the minimum number of moves.

Algorithm
Iterate through all possible values of a and b.
For each pair:
Initialize a BFS queue.
Mark visited positions.
Explore all valid KnightL moves.
Record the minimum moves to reach the destination.
Print the resulting matrix.
Complexity Analysis
Time Complexity
BFS for one (a, b) pair: O(n²)
Total pairs: (n - 1)²

Overall:

O(n⁴)
Space Complexity
O(n²)

for the visited matrix and BFS queue.

Example
Input
5
Output
4 4 2 8
4 2 4 4
2 4 -1 -1
8 4 -1 1
Explanation

For each (a, b) pair:

(1,1) → 4 moves
(1,2) → 4 moves
(1,3) → 2 moves
(1,4) → 8 moves
and so on.

Some pairs cannot reach the destination, resulting in -1.

Key Idea

The shortest path problem on a chessboard can be solved efficiently using Breadth-First Search (BFS). By running BFS for every possible KnightL movement pattern (a, b), we can determine the minimum moves required to reach the target square or detect when it is impossible.
