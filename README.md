# Rubik's Cube solver — make.fun bounty entry

A deterministic two-phase (Kociemba) Rubik's Cube solver in a single TypeScript file, entered in
[make.fun's “Build the best Rubik's Cube solver” bounty](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129).

## Running it

Node 22 or newer, no dependencies:

```sh
MAKEFUN_INPUT_DIR=./input MAKEFUN_OUTPUT_DIR=./output node main.ts
```

Each `input/<id>/cube.txt` holds one cube as a 54-letter facelet string (`U R F D L B`, nine facelets
per face, row by row). The solver writes `output/<id>/solution.txt`: space-separated face turns
(`U`, `R'`, `F2`, …) that take the cube to solved.

## How it works

* **Moves from geometry.** The six face turns are not typed in as cubie tables. Every sticker is placed
  as a point and an outward normal on the unit cube from the net's layout, and a clockwise quarter turn
  rotates the stickers of one layer by 90° about that face's normal. Applying the resulting facelet map
  to the identity cube yields the six cubie moves; every other table is built from them at run time.
* **Two phases.** Phase 1 searches move sequences that bring the cube into the subgroup
  `<U, D, R2, F2, L2, B2>`, tracked by twist, flip and UD-slice coordinates; phase 2 finishes the cube
  inside that subgroup using corner permutation, UD-edge permutation and slice permutation.
* **Pruning.** Breadth-first distance tables over pairs of coordinates are built at start-up (a second or
  two), so the repository ships code rather than precomputed data.
* **Deterministic budget.** Both phases are IDA* pruned by those tables, and the effort is capped in
  **search nodes**, never in seconds: the same input set always produces byte-identical output. The run
  spread over ten cubes finishes in roughly 20 seconds on one core here.

Typical results: about 19–20 moves per cube on the bounty's practice set, with no cube left unanswered.

## Licence

MIT — see [LICENSE](LICENSE).
