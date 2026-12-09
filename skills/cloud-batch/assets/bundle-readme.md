# Bundle: NAME

Line of work: NAME
Prepared on: YYYY-MM-DD HH:MM UTC

## What To Check

- Base commit (main): FULL COMMIT
- Commits in the bundle, oldest first: FULL COMMIT, FULL COMMIT
- Branch inside the bundle: refs/heads/BRANCH
- Proof the person chose: every commit alone, every commit built with tests at the head, or the head only

## Machine It Needs

- Kind: such as Linux x86-64 with nested virtualization, Windows desktop session, Mac, GPU
- Peak memory per job: such as 17 GB for an ASan link
- Disk per build tree: such as 40 GB for a Debug tree, removed when the job ends
- Expected duration: such as 35 minutes, measured on YYYY-MM-DD
- Exclusive use of the machine: yes or no
- Pins every CPU on purpose, as a load test does, so it needs a machine of its own: yes or no
- Compile jobs and link pool, to add up with the other jobs on the machine: such as `-j 8` and 2 links

## Dry Run Done Locally

- [ ] Run `git bundle verify NAME.bundle`, inside a clone that has the base commit
- [ ] The command `git bundle list-heads NAME.bundle` shows the branch above
- [ ] `uv run --no-project --python 3.11 python -m py_compile run.py`
- [ ] Every pinned tool the job needs is in this folder, with its SHA-256 checked against the pin, so the job downloads nothing
- [ ] The first steps (clone, fetch the bundle, list the commits) ran in a temporary folder

## Exact Command

```bash
uv run run.py batch/results/NAME
```

The runner fetches the bundle by its absolute path, builds each commit that the chosen proof names in a fresh worktree and build folder, removes each build folder when its steps end, writes `summary.txt` and one log per step, and exits non-zero when any step failed. Its option `--only <steps>` reruns only the named steps after a failure of infrastructure.

## Expected Results

- Steps that must pass: LIST
- Steps that must fail (checked the other way): LIST, or none

## Logs To Send Back

- `batch/results/NAME/summary.txt`
- The log `batch/results/NAME/<step>.log` for every failed step
- Any test artifacts: LIST
