# Futoshiki Blitz — Fastest Inequality Grid Solver

Entry for the make.fun bounty
[Futoshiki Blitz: Fastest Inequality Grid Solver](https://make.fun/c/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989)
($2 pool, top 3). Free entry.

![make.fun](https://make.fun/badge/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989.svg)
![rank](https://make.fun/badge/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989/gevakenzie7/futoshiki-blitz-solver/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989/gevakenzie7/futoshiki-blitz-solver/reward.svg)

`main.py` (Python 3.13, standard library only) reads a batch of Futoshiki
puzzles from `/input/<id>.in` (or `MAKEFUN_INPUT_DIR`) and writes the solved
grids to `/output/<id>.out` (or `MAKEFUN_OUTPUT_DIR`). Run by hand with no
input directory, it reads stdin and writes stdout, so the brief's sample
check works locally.

## Algorithm

Queue-driven constraint propagation over bitmask domains, then MRV search:

- a singleton value leaves its row and column;
- each inequality `a < b` trims `b` above `min(a)` and `a` below `max(b)`,
  so bounds travel through chains of still-empty cells;
- hidden singles are maintained incrementally with per-unit value counters
  (a value with one home left in a row/column is forced immediately);
- branching picks the cell with the fewest remaining values, ties broken by
  inequality degree, values ascending;
- a node-budget restart portfolio (descending / no-tie / seeded shuffle)
  guards against a pathological value ordering on a single puzzle.

## Local checks

All three public examples reproduce byte-exactly. The solver was also fuzzed
against a brute-force counter on small grids (including unsolvable and
non-unique inputs) and against generated minimal-clue 6x6–8x8 puzzles.
