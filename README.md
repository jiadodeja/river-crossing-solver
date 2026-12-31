# Lion, Goat, and Grass River Puzzle

A Python project for my AI course. It solves the classic river puzzle with four search algorithms and compares them.

## The puzzle

A farmer has a lion, a goat, and some grass on one side of a river. His boat can carry the farmer plus one item at a time. Two things are not allowed:

- The lion cannot be left alone with the goat.
- The goat cannot be left alone with the grass.

The goal is to get everything to the other side.

## How I set it up

- A state is four True/False values: `(farmer, lion, goat, grass)`. False means the starting side and True means the other side.
- `is_valid` checks that a state is safe.
- `get_successors` lists every safe state you can reach in one move.
- The goal is `(True, True, True, True)`.

All four programs use these same pieces. Only the search part is different.

## Files

| File | What it does |
|---|---|
| `river_crossing_bfs.py` | Breadth-first search (Part 1) |
| `river_crossing_dfs.py` | Depth-first search (Part 2.1) |
| `river_crossing_ids.py` | Iterative deepening search (Part 2.2) |
| `river_crossing_astar.py` | A* search (Part 3, bonus) |

## How to run

You only need Python 3. There is nothing to install.

```
python river_crossing_bfs.py
python river_crossing_dfs.py
python river_crossing_ids.py
python river_crossing_astar.py
```

Each program prints every step with both sides of the river, then a summary. The A* program also prints h(n) at each step.

## Results

| Algorithm | Steps | Nodes expanded | Max frontier size |
|---|---|---|---|
| BFS | 7 | 9 | 2 |
| DFS | 7 | 9 | 3 |
| IDS | 7 | 35 | 3 |
| A* | 7 | 9 | not measured |

All four found a solution with 7 steps, which is the shortest possible. There are two different 7-step solutions (lion first or grass first), so the exact steps can differ between algorithms.

## A* heuristic

h(n) = the number of items (lion, goat, grass) still on the starting side.

This is admissible because the boat carries one item per trip, so you need at least one trip for each item still waiting. The heuristic never guesses higher than the real cost. Only the goal state has h = 0.

## What I learned

- BFS always finds the shortest solution because every step costs the same.
- DFS found a shortest solution here, but only because both possible routes in this puzzle are 7 steps. It is not guaranteed to in general.
- IDS expands more nodes because it repeats work at each depth limit. The trade is that it only remembers the path it is on, so it would use much less memory on a bigger problem.
- A* expanded the same 9 nodes as BFS. The puzzle only has 10 reachable states, so the heuristic had nothing to skip. If h(n) is always 0, A* turns into BFS.

## Notes

- Written in Python using only the standard library (`collections.deque` for BFS and `heapq` for A*).
- The output is the same every time you run it.
- This is a course project, not a production tool.
