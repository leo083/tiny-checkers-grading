# tiny-checkers-grading

Free parallel grading for the [tiny-checkers](https://github.com/leo083/tiny-checkers-4kb)
make.fun entry (`tiny-checkers-01-run-20261201`).

## Why a separate repo?

The entry repo must stay tiny: `main.py` + `LICENSE` + `README.md` = 6,253 bytes
against the competition's 8,192-byte repo-total cap (1,939 bytes of headroom).
This workflow file alone is ~3.6 KB — putting it in the entry repo would break
the entry. Grading infrastructure lives here instead, and checks the engine
repo out at whatever ref you ask for.

## How to run

Actions tab → **grade** → **Run workflow**:

| Input | Default | Meaning |
|---|---|---|
| `engine_repo` | `leo083/tiny-checkers-4kb` | Repo holding the engine (`owner/repo`) |
| `engine_ref` | `main` | Branch, tag or commit to grade |
| `trials` | `2` | Parallel trial jobs (1–20, clamped) |
| `instances` | `2` | Practice instances per trial job |

Each trial job is independent: it downloads the **current** kit from
`https://make.fun/c/tiny-checkers-01-run-20261201/kit`, verifies it (tarball
sha256 against `kit.json`, then every file against the kit manifest), and runs
`makefun grade-local --driver docker` on the standard GitHub-hosted runner
(4 vCPU / 16 GB, Docker preinstalled, free on public repos, 20 concurrent
jobs). One trial is ~4 minutes of games, so a job with 2 instances takes
roughly 8–10 minutes plus setup.

## Results

- Each job's Elo / score lines are appended to its step summary.
- Full per-trial output is uploaded as an artifact named `trial-N`
  (`results/` from the grader plus `grade.log`).
- To compare two engines, run the workflow twice (once per ref) with the
  same `trials` / `instances`, then compare the trial artifacts.

## What this never does

- No submission to make.fun, no login, no keypair, no wallet. It only runs
  the kit's local grader. Submissions still go through the normal flow.
