# Rubik's Cube Solver — make.fun bounty

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/Erwansyah88/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/Erwansyah88/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![Referral](https://img.shields.io/badge/referral-302vjsmf-green)](https://make.fun/r/302vjsmf)

Entry for the [Rubik's Cube solver bounty](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206) (6 December 2026, $150): one program that solves all ten cubes of a set in a single run.

## What it does

`main.ts` (Node 22, standard library only) reads `/input/<id>/cube.txt` — a 54-letter facelet string in Kociemba order — and writes `/output/<id>/solution.txt`, a whitespace-separated move string in the half-turn metric. Every cube is a random 16–18 move scramble, so each can be solved in at most that many moves; the solver aims for solutions at or under par (14–16 moves).

## Method

Herbert Kociemba's two-phase algorithm, implemented from scratch:

- **Cubie model** — corners and edges with orientation, plus the 18 face turns.
- **Coordinates and pruning tables** — twist, flip, slice, URFtoDLF, URtoDF and FRtoBR coordinates with exact move and pruning tables, all built at start-up from the cubie model.
- **Search** — phase-1 depth climbs from 0; every phase-1 leaf that lands in the subgroup gets a phase-2 search with iterative deepening. Only a solution shorter than the best so far is kept, which tightens the bound for the rest of the walk.
- **Three frames** — each cube is solved with the U/D, F/B and R/L axes on top (a frame rotation is a relabelling built from the 3D coordinates of the 54 facelets), and the shortest solution wins.
- **Deterministic** — the search is budgeted by counted nodes, never by the clock, so two runs write byte-identical outputs. No network, no files outside `/bot`, `/input`, `/output` and `/tmp` are read, and every path is resolved from the script's own location.

## Verified results

| Set | Score | Solved | Wall time |
| --- | --- | --- | --- |
| Practice set (kit) | **697,332** | 10/10 | ~20 s |
| Fresh set (kit generator, new seed) | **690,081** | 10/10 | ~20 s |

House baseline (make.fun two-phase 1.0.0) scores 585,405 on the practice set. Solutions run 17–20 moves (par 14–16). Two runs on the fresh set produced byte-identical outputs, and both runs were launched from a foreign working directory (`/tmp`), as the grader does.

Per-cube practice results (moves / par): i001 19/16, i002 20/14, i003 19/15, i004 20/14, i005 19/16, i006 19/14, i007 20/16, i008 18/15, i009 19/15, i010 18/15.

## Run it

```sh
node main.ts
```

With `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` set, those directories are used instead of `/input` / `/output`.

## License

MIT — see [LICENSE](LICENSE).
