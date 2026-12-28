# Set Cover Blitz — packing-bound DFS with dominance filter

[![make.fun · u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499](https://make.fun/badge/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499.svg)](https://make.fun/bounty/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499)
[![rank](https://make.fun/badge/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/karmilanerila/set-cover-blitz-stuck2013/rank.svg)](https://make.fun/bounty/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499)
[![reward](https://make.fun/badge/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/karmilanerila/set-cover-blitz-stuck2013/reward.svg)](https://make.fun/bounty/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499)

Exact minimum set cover in pure Python, no dependencies.

## Algorithm

- Each subset is a Python int bitmask over the universe.
- Dominated options are removed before search: a subset that is
  contained in another subset can never be part of a strictly
  better cover, so it is dropped.
- A coverage-need filter keeps only options that can still help
  reach the incumbent bound.
- Branch-and-bound DFS branches on the uncovered element with the
  fewest covering options (MRV), which fails fast.
- A packing lower bound (pairwise-disjoint uncovered elements,
  each needing its own subset) prunes branches that cannot beat
  the best cover found so far.
- A greedy cover seeds the initial upper bound.

## Interface

- If `/input/*.in` files exist, each is solved and written to
  `/output/<name>.out`.
- Otherwise the program reads stdin and writes stdout.
- Input format: `T` test cases; each case is `U M` followed by
  `M` subsets, each given as `k` then `k` 0-based element ids.
- Output: one integer per case, the minimum number of subsets,
  or `-1` when the universe cannot be covered.

## Verification

- Official kit examples: exact match.
- Differential fuzzing against brute force on small random
  instances: 0 mismatches (800 cases this session, 3000 in the
  earlier session that produced this candidate).
- Local benchmark on the official examples (median total):
  1203 ms for this solver vs 1966 ms for the previous baseline
  on the same machine and inputs.
- Live leaderboard at build time: Top 1-3 at 93.9 / 102.9 /
  119.6 ms, incumbent entry 980 ms at rank 335. This candidate
  is expected to land well below the incumbent but still far
  from the paid places; stated plainly, paid probability is
  near zero and the entry is an iteration step, not a claim.

## Run

```sh
python3 main.py < input.txt
```

## Notes

The solver is a single file (`main.py`) so the graded program is
exactly the code described above. Edge cases covered: empty
universe, uncoverable universe (`-1`), duplicate subsets, and
subsets that cover nothing.
