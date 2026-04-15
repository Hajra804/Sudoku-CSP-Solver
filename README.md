# Sudoku-CSP-Solver
A Constraint Satisfaction Problem (CSP) based Sudoku solver using backtracking search and constraint validation to efficiently solve puzzles of varying difficulty.
## Overview

This project solves Sudoku puzzles using core AI concepts:

- CSP formulation (variables, domains, constraints)
- Backtracking search
- Constraint propagation
- MRV heuristic (Minimum Remaining Values)

## Features

-  Constraint Propagation (reduces search space)
-  MRV Heuristic for variable selection
-  Backtracking with pruning
-  Solves easy, medium, and hard puzzles
-  Tracks performance (calls & failures)
-  Clean and readable Python implementation

---
## Complexity
Time: O(9^m) (m = empty cells)
Space: O(m)
Constraint propagation significantly reduces practical runtime.

## Output
For each puzzle:
.Solved Sudoku grid
.Backtracking calls
.Failure count
