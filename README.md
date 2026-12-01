# Rubik's Cube Solver — two-phase, node-budgeted

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/thelxy535/makefun-rubiks-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/thelxy535/makefun-rubiks-cube-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A solver for make.fun's [Build the best Rubik's Cube solver](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129) bounty, written as one self-contained TypeScript file (`main.ts`, no dependencies). **Owner:** thelxy535.

## How it works

Kociemba's two-phase algorithm, implemented from the algorithm's published description:

- **Phase 1** brings the cube into the subgroup `<U, D, R2, F2, L2, B2>` — every edge oriented, every corner oriented, and the four middle-slice edges in the middle slice.
- **Phase 2** solves inside that subgroup with its ten moves only.
- Both phases are IDA* searches guided by pruning tables (corner/edge orientation × slice for phase 1; corner/edge permutation × slice permutation for phase 2). The tables are **generated at start-up** by breadth-first search from the solved state, so the repository ships no table data and stays far below the 1 MiB cap.
- Unlike a first-solution solver, the search **keeps looking for shorter solutions** after the first one, within a fixed budget of 25,000,000 search nodes per cube. The budget counts nodes, never the clock, so two runs of the same input produce byte-identical output.
- Only solutions of at most 22 moves are looked for in the main pass (the house baseline's cap); a fallback pass with a larger budget and cap exists so no cube can go unanswered.

## Practice-set results

Measured on the kit's practice set (scrambles of 16–18 moves, par = scramble − 2), scored with the kit's own scorer:

| | This solver | House baseline (two-phase 1.0.0) |
| --- | --- | --- |
| Score (of 1,000,000) | **662,198** | 564,967 |
| Mean solution length | **19.5 moves** | 21.8 moves |
| Instances answered | 10 / 10 | 10 / 10 |

Solution lengths per instance: 16, 20, 20, 21, 19, 20, 20, 19, 20, 20 — ahead of the baseline on every one of the ten instances. A full run (table generation plus all ten cubes) takes about 13–18 s on a development machine, inside the 60 s wall for the whole set; the two verification runs produced byte-identical outputs.

## Run it

```sh
# /input/<id>/cube.txt -> /output/<id>/solution.txt
node main.ts

# Local run on the kit's practice set:
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Node 22+ (types are stripped natively; the file is plain JavaScript in a `.ts` file). No packages to install.

## Files

| File | Job |
| --- | --- |
| `main.ts` | The whole solver: cubie model, coordinates, move/pruning table generation, two-phase search, entry point |
| `LICENSE` | MIT |
| `.makefun/owner.json` | make.fun claim file naming the payout wallet |

## License

MIT — see [LICENSE](LICENSE).
