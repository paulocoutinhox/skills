# Batches, bundles and the batch runner

Read this when you design a batch, prepare bundles, write the step runner, attach work to a running machine or read results. Everything here comes from real batch runs on Linux, Windows and macOS machines. The commands are the native tools of Git, Ninja, Make, rsync and OpenSSH.

## Never rent a machine for one check

Rent a machine only for a batch. A batch is everything that needs a machine of that kind right now, run in one session, in parallel where memory allows. Where CI is free, as for a public repository, the full CI run on each line's branch is the main gate (see [CI and caches](ci-and-cache.md#free-ci-as-the-main-gate)), and a paid batch holds only what that run does not:

- Every commit of a branch built on its own, since CI proves only the head;
- A second compiler over a whole line, such as GCC next to Clang;
- The sanitizers (ASan with UBSan, TSan) over a line;
- The GPU tests, when the machine has a GPU;
- The fuzzers;
- The benchmarks and load tests, each load test on a machine of its own (see [load tests](#load-tests-get-their-own-machine)).

Without free CI, the batch also holds the head's full tests and the web and Android builds.

Startup costs minutes every time: launch, waiting for SSH, cloning or fetching, and warming caches. Setting up toolchains from zero costs much longer. So one large machine running several jobs at once is cheaper than several small machines, and a prepared image is cheaper than installing tools at every launch.

When several lines of work (people or agents) are ready at the same time, they share one batch machine. The full CI matrix runs by hand once per block of work, not once per commit. Push CI stays small, such as a format check plus unit tests on two systems.

## A rented machine never sits idle

The person pays for every hour of a rented machine, and idle paid time is the most common waste. So a rented machine never sits idle, not even a minute:

- **Queue before it is ready.** The bundles, the run scripts and the pinned tools of its first jobs are ready before the launch, and they start as soon as SSH answers.
- **Keep a backlog for each kind of machine.** The coordinator keeps a list of useful work that each kind of machine can run, ordered by value: per-commit gates, a second compiler over a line, sanitizers, GPU tests, benchmarks, simulator and UI tests and app builds. Lines of work add to it as their bundles get ready.
- **Start the next job the moment one ends.** The controller watches the runners and starts the next job from the backlog when one ends, within the vCPU and memory sums of [several bundles on one machine](#memory-decides-the-parallelism-not-the-cores). Nobody waits for a report to read before the machine gets more work.
- **A machine with a minimum lease runs work for its whole lease.** A cloud Mac billed for 24 hours is paid for those hours whether it works or not, so its backlog holds a full day of Apple work, with longer runs, such as UI tests on many simulators and every Apple slice, saved for its later hours.
- **A machine without a lease ends with its backlog.** When the backlog of its kind is empty and no runner is left, the machine is deleted and the deletion is proven. An empty backlog never keeps a machine running in case work comes.

## Lines of work hand over bundles, not machines

A line of work never rents a machine. When its work is ready for a batch, it leaves a bundle folder with three files:

| File | Content |
| --- | --- |
| `<name>.bundle` | A git bundle with only the commits the remote lacks: `git bundle create <name>.bundle origin/main..<branch>`. |
| `run.py` | Every step of the job, in order, using the batch runner pattern below. |
| `README.md` | The exact command to run, the machine kind it needs, the expected duration and memory, and the logs to send back. Use [the bundle README template](../assets/bundle-readme.md). |

One coordinator runs the shared batch line once or twice a day with every ready bundle. While a batch runs, the lines of work keep working on their next task. Nobody waits idle for a machine.

**Bundles are replaced, not stacked.** When a line of work fixes something after its batch started, the coordinator stops the obsolete run on the shared machine to free capacity and attaches the new bundle. Record the swap in the tracker.

## Work in blocks of 5 to 10 tasks

A line of work groups 5 to 10 related tasks into one block, such as the fixes of one subsystem or the steps of one feature. It implements every task of the block, one commit per task, and only then compiles everything once and runs the whole test and check set once: the format and lint checks, every build, every test program and the full CI run. It does not build and test after each task.

1. **Implement.** Write each task and commit it on its own. Only quick checks that need no build, such as a syntax or format check of the changed files, run between tasks.
2. **Gate once.** Build the head of the block and run every check in one run, with every error in that run (`ninja -k 0`, every step to the end). Start one full CI run on the branch.
3. **Fix where it broke.** Put each fix into the commit that caused the failure, for example with `git commit --fixup <commit>` and `git rebase --autosquash`, so every commit stays correct on its own. Never stack a later fix commit over a broken one.
4. **Gate again, once.** Run the same set one more time on the fixed block. Repeat only if that run still fails.
5. **Prove each commit.** Hand the block to the batch line as one bundle. The paid batch builds every commit alone from a fresh tree, as [fresh trees](#fresh-trees-or-the-gate-is-a-lie) describes, so a commit that only passes with its neighbors still fails.

**Why it saves time.** Each gate pays a fixed cost before any test runs: starting a machine or a CI job, waiting in the CI queue, setting up the toolchain, fetching dependencies and warming the compiler cache. A block pays it once instead of once per task. The compiler cache shares the objects of every commit, so the gate of the block and the per-commit builds compile mostly what changed. One block also means one batch machine and one full CI run, fewer launches, fewer queue waits and fewer runs for the coordinator to read.

**How to size a block:**

- **The chance of conflict.** Tasks that edit the same files or depend on each other's results mix their failures. Keep such blocks near 5, and put unrelated work in another block.
- **The distance in the code.** Tasks far apart in the code, such as a tooling fix and a shader fix, fail on their own, so a block of them can reach 10. Tasks in one module share risk and fit a smaller block.
- **The cost of a failed gate.** When one run of the full set takes hours, such as sanitizers over a large tree, a failure costs a whole rerun. Keep those blocks small, so each fix round stays short.
- **Stay under 10.** Past about 10 tasks, a failed gate points at too many possible causes, the fixup rebase touches many commits, and the block sits for days without feedback. Each block should finish in about a day, as work in small batches recommends.

**How it fits the other rules.** Each commit still builds in a fresh tree and build folder. The runner keeps its honest exit status and runs every step even after one fails, so one gate shows every error of the block. Results still sync every minute. One coordinator still runs the batch line and puts the blocks of several lines on one machine. A block never loosens a test: a failure is fixed at its cause, in its commit.

**Example.** A line of work has 7 tasks in one engine: three fixes in the physics module, two in the UI and two in the build scripts. It writes and commits all seven with only format checks between them. The single gate builds the head with two compilers and runs every test: two UI tests fail, both caused by the fifth commit. The line puts the fix into that commit with a fixup, runs the gate once more and it passes. It starts one full CI run and hands one bundle of 7 commits to the coordinator, whose next batch machine builds each commit alone. The block cost two local gates, one CI run and one share of a batch machine, where task by task it would have cost seven of each.

## Build first, rent second

A paid machine never waits while someone writes a script. Prepare everything locally first: bundles, scripts, batch files, signed packages and test lists. Then dry-run every batch locally before it reaches the cloud:

1. Resolve every ref to its commit with `git rev-parse <ref>`, and write the commit into the README.
2. Run `git bundle verify <name>.bundle` on each bundle, inside a clone that has the bundle's base commits.
3. Check that the bundle holds the expected branch with `git bundle list-heads <name>.bundle`.
4. Check the syntax of every script: `uv run --no-project --python 3.11 python -m py_compile run.py` for Python and `bash -n <script>` for an existing shell script.
5. Run the first steps of each job in a temporary folder: clone, fetch the bundle, list the commits. Stop before the long build.

One bundle failed in the cloud after 3 seconds because of a relative path. A dry run would have caught it for free.

Two more checks belong to the dry run:

- **Give every bundle a ref.** `git bundle create` packs references, so it refuses a raw commit hash as the tip. Name a branch, or create a tag for the job, and write that ref into the README.
- **Rebase old branches onto current main before the batch.** A project that rebuilds one release version of a pinned tool in place, keeping its version and changing its hashes, breaks the download of the old pin in older commits. Per-commit tests of a branch made before that rebuild then failed at configure, on every commit, for a reason the branch did not cause.

**Pinned tools travel with the bundle.** Downloads of release assets can fail for hours while the status page shows no problem (see [CI and caches](ci-and-cache.md#release-downloads-fail-now-and-then)). So the controller downloads every pinned tool the job needs, such as a compiler or an SDK archive, once, checks its SHA-256 against the pin, and puts it in the bundle folder. The job uses the file in place. When the job runs inside the bundle folder, it must not copy the archive onto itself: `cp` fails with "are the same file". Rerun a step only when a download of infrastructure failed, never when a test failed.

## Fresh trees, or the gate is a lie

Copying a tree with `rsync -a` onto an older build folder keeps old modification times. Ninja then decides that nothing changed, does not rebuild, and the gate passes on old objects. This happened and made a gate meaningless.

Every gate builds each commit from a fresh `git worktree`, `git clone` or `git archive`, in a build folder that only that commit ever used. Send commits as git bundles and fetch each bundle into a clone at current main:

```bash
git -C repo fetch "$(realpath ../bundles/feature.bundle)" 'refs/heads/*:refs/remotes/bundle/*'
git -C repo worktree add --detach ../trees/feature-c1 <commit>
```

Always turn the bundle path into an absolute path. The command `git -C repo fetch <relative path>` resolves the path inside `repo`, not inside the folder you ran it from, and fails. This cost one line of work a whole batch. In Python, use `Path(bundle).resolve()`.

## The batch runner reports failures honestly

A job's runner exits non-zero when any step failed, and the batch summary trusts only that exit status. A script that ends with `echo` or `grep` reports failed runs as PASS, because the last command succeeded.

Rules for every runner:

- Print `START <step> <UTC time>` and `END <step> status <n>` for every step, and write one log file per step.
- Keep running the other steps after a failed step, so one batch reports every error at once instead of one error per paid run.
- Keep building after the first compile error with `ninja -k 0` or `make -k`.
- Order the steps from quick, likely-to-fail checks (format, lint, a syntax check, the unit tests of the changed area) to the long ones. All steps still run.
- Give every step a time limit. When it runs out, the step fails with a sentence that names the limit.
- Check an expected failure the other way. A regression check that must fail with the fix reverted makes the run fail when it passes. A step that timed out or could not start is a failure even when it was expected to fail, since it proved nothing.
- End with `PASSED every step` or `FAILED <steps>`, and exit with status 1 when anything failed.
- Never send a step's or a driver's stderr to `/dev/null`, and never pipe a command through `tail` or `head` when its exit status matters. A pipe returns the status of its last command unless `set -o pipefail` is on. A driver that hid its stderr exited 0 after `git bundle create` refused its input, and nothing had run.

Write runners in Python and run them with uv. This example shows the pattern. Replace the steps with the project's real commands:

```python
# /// script
# requires-python = ">=3.11"
# ///

import os
import signal
import subprocess
import sys
from dataclasses import dataclass
from datetime import UTC, datetime
from pathlib import Path


@dataclass
class Step:
    name: str
    command: list[str]
    timeout_minutes: int
    expect_failure: bool = False


STEPS = [
    Step("format", ["cmake", "--build", "build/gcc", "--target", "check-format"], 10),
    Step("build-gcc", ["ninja", "-C", "build/gcc", "-k", "0"], 60),
    Step("test-gcc", ["ctest", "--test-dir", "build/gcc", "--output-on-failure"], 45),
    Step("regression-without-fix", ["ctest", "--test-dir", "build/reverted", "-R", "regression"], 20, expect_failure=True),
]


def utc_now() -> str:
    return datetime.now(UTC).strftime("%Y-%m-%dT%H:%M:%SZ")


def report(summary: Path, line: str) -> None:
    print(line, flush=True)

    with summary.open("a") as file:
        file.write(line + "\n")


def stop_tree(process: subprocess.Popen) -> None:
    os.killpg(process.pid, signal.SIGTERM)

    try:
        process.wait(timeout=30)
    except subprocess.TimeoutExpired:
        os.killpg(process.pid, signal.SIGKILL)
        process.wait()


def run_step(step: Step, log_folder: Path, summary: Path) -> bool:
    log_path = log_folder / f"{step.name}.log"
    report(summary, f"START {step.name} {utc_now()}")

    with log_path.open("w") as log:
        try:
            process = subprocess.Popen(step.command, stdout=log, stderr=subprocess.STDOUT, start_new_session=True)
        except OSError as error:
            log.write(f"The step could not start: {error}.\n")
            report(summary, f"END {step.name} status 127")
            return False

        timed_out = False

        try:
            status = process.wait(timeout=step.timeout_minutes * 60)
        except subprocess.TimeoutExpired:
            stop_tree(process)
            log.write(f"The step ran past its limit of {step.timeout_minutes} minutes and was stopped.\n")
            status = 124
            timed_out = True

    report(summary, f"END {step.name} status {status}")

    if timed_out:
        return False

    if step.expect_failure:
        return status != 0

    return status == 0


def main() -> int:
    log_folder = Path(sys.argv[1]).resolve()
    log_folder.mkdir(parents=True, exist_ok=True)
    summary = log_folder / "summary.txt"
    summary.write_text("")
    failed = [step.name for step in STEPS if not run_step(step, log_folder, summary)]

    if failed:
        report(summary, f"FAILED {' '.join(failed)}")
        return 1

    report(summary, "PASSED every step")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Run it as `uv run run.py batch/results/<run name>`, from the batch user's home folder, which is the folder the minute sync copies. It writes `summary.txt` and one log per step into that folder. The header tells uv which Python to use, whatever Python the machine has. It starts each step in its own process group, so a time limit stops the whole tree of compilers and test programs, not only the first process. A process that ignores the stop signal is killed after 30 seconds. Process groups and `os.killpg` exist on Linux and macOS only. On Windows, start each step with `creationflags=subprocess.CREATE_NEW_PROCESS_GROUP` and stop the tree with `taskkill /T /F /PID <pid>`.

The coordinator reads the step logs, not only the summary. A summary line can hide a skipped suite, a test that never started or a warning that the project treats as an error.

## Memory decides the parallelism, not the cores

Running out of memory kills batches. With 16 compile jobs per build on 32 GB, the machine ran out of memory, and ASan links killed the runners.

Measure the peak memory of each kind of link and size a link pool from the machine's memory. Typical peaks for a large C++ project, as an example to replace with your own measurements:

| Link kind | Peak seen | Budget per link |
| --- | --- | --- |
| ASan with line debug info | About 12 GB | About 17 GB |
| TSan | About 7.6 GB | About 10 GB |
| LTO | About 4.3 GB | About 6 GB |
| Plain link | About 3.4 GB | About 5 GB |

Limit links with a Ninja job pool from CMake, and keep an override variable so a smaller machine can lower it:

```cmake
set(PROJECT_LINK_JOBS 2 CACHE STRING "Links that run at the same time.")
set_property(GLOBAL APPEND PROPERTY JOB_POOLS link_pool=${PROJECT_LINK_JOBS})
set(CMAKE_JOB_POOL_LINK link_pool)
```

A working split on a 32 vCPU, 64 GB machine was about 8 compile jobs per build with 4 builds at once. Sanitizer builds, fuzzers and the Android emulator take the machine one job at a time. Keep about 15 % of memory free. Watch `free -g` and `uptime` while the batch runs. A load average far above the core count means the machine is oversubscribed and every job slows down.

**Several bundles on one machine share it.** Before a bundle starts or attaches, add up the compile jobs of every job that will run at once and keep the sum within the machine's vCPUs. Add up their link pools the same way and keep their peak memory within the machine's memory, with the 15 % margin. Lower each job's `-j` and link pool from its run script when the sum does not fit, or wait for a running job to end.

## Disk decides it too

A 120 GB root disk filled up with six Debug build trees at once plus another job, and every job that wrote next failed. Size the disk for the trees that run in parallel, from the measured size of one tree of each kind, plus the job's other files and about 15 % free, and keep the parallel jobs within it the same way as within memory. Watch `df -h` with `free -g` while a batch runs.

If the disk fills anyway, grow it online instead of starting again (the commands for AWS are in [AWS](aws.md#grow-the-disk-of-a-running-machine)), then rerun only the jobs that the full disk broke, each from a fresh tree.

## Sync results every minute

Sync the results folder back to the controller every minute, so a reclaimed spot machine loses only the steps in flight. The session's own known_hosts file is explained in [safety and cleanup](safety-and-cleanup.md#access-to-the-machine):

```bash
rsync -az -e "ssh -i ~/.ssh/<project>-batch-<session> -o UserKnownHostsFile=~/.ssh/<project>-batch-<session>.known_hosts -o StrictHostKeyChecking=accept-new -o BatchMode=yes" batch@<host>:batch/results/ <local results folder>/
```

A Windows host has no rsync, so its sync copies the results folder with `scp -r` over the same SSH options. A spot machine was once reclaimed after 67 minutes, and every unsynced result was lost. Long jobs on spot capacity need checkpoints: split them into steps whose results sync as each step ends.

## Load tests get their own machine

A load test that pins every CPU on purpose, such as a stress run with CPU hogs, slows everything next to it. On a shared machine it made the timing and allocation tests of the other jobs flaky. So a load test runs alone, on a small machine of its own, and its machine is sized for the load test, not for builds.

## Bisect in the cloud, with the base first

When a check fails on a line of commits, one job runs that check in fresh trees, first at the base (main), then at each commit of the line in order:

1. **The base first.** If the base fails too, the problem belongs to another owner, such as main or a dependency. The line is not blocked by it. Report it to whoever owns main, and keep the line going.
2. **Then each step,** until the first commit that fails. That commit carries the problem.
3. **Stop early.** The answer often comes from the first step. Once the remaining steps no longer change the answer, delete the machine instead of letting it finish them.

## Detect a lost machine

When SSH fails, ask the provider for the machine state (`aws ec2 describe-instances`, `az vm get-instance-view`, `gcloud compute instances describe`). A terminated spot machine means the batch lost its in-flight steps: report which steps finished and rerun the rest. If the machine still runs but SSH has failed for 10 minutes, report it to the person. Check first whether the caller's public IP changed, which stops the firewall rule from matching.

## Attach more work to a running machine

New bundles can join a running machine. Give the controller's batch script (the orchestrator) an attach mode, such as `--attach <session> --name <name>`, and give each attached run its own folders, logs and summary.

The batch that launched a machine once deleted it when its own jobs ended, which killed four attached runs. Use one of two fixes:

- The deleting batch waits until no runner of any batch is left on the machine. Check with `pgrep -f '[r]un.py '` over SSH. The bracket stops `pgrep` from matching the SSH shell that runs it.
- Or the first batch launches with a keep option, such as `--keep`, and the coordinator deletes the machine after the last attached run.

**Attaching does not extend the timer.** Work that joins a running machine does not move its shutdown timer. A timer was once too short for work added later. Before attaching, compare the new job's estimate with the time left on the timer:

- If it fits, attach;
- If it does not, extend the timer on the machine with `sudo shutdown -h +<minutes>` and record the new time in the tracker, or launch a new session for the new work.

Size the timer of a planned batch for everything that will attach to it, not only for the first bundle.

Never edit a script that a batch is running. The bash shell reads a script while it runs it, so an edit changes or breaks that run. The zsh shell buffered the whole script in one test, so an edit there did nothing. Neither behavior is something to rely on. Give each run its own copy of the runner, named after the run, such as `~/<run name>-run.py`, and change the next run instead.

To stop an obsolete run, kill the process tree of that job alone. Walk the children with `pgrep -P <pid>` recursively from the job's runner, then send `kill -TERM` to every process found, children first. Never kill by a broad name that other jobs share.

## Get the code onto the machine

- **A public repository:** The machine clones it from the Git host, since datacenter bandwidth is fast and a home upload is slow. Then it fetches a small bundle that holds only the commits the remote lacks (`git bundle create <name>.bundle origin/main..<branch>`). A 155 MB full-history bundle is never needed.
- **A private repository,** in order of preference:
  - A bundle made from the last commit that the machine's prepared image already holds, so no credential reaches the machine;
  - A read-only deploy key made for the session and removed after it;
  - A fine-grained token with read-only contents access, used once and never stored. The controller sends it through stdin of the SSH command, as for the cache credentials, and the machine runs:

    ```bash
    IFS= read -r GIT_TOKEN
    export GIT_TOKEN
    git -c credential.helper='!f() { echo "username=<account name>"; echo "password=$GIT_TOKEN"; }; f' clone https://github.com/<owner>/<repo>.git repo
    unset GIT_TOKEN
    ```

    The helper prints the token to Git from the environment, so it never appears in a command line or a file.
- **Never bake a credential into an image.**
- Compress big transfers with `zstd`, and send logs back with `rsync -az`, which copies only what changed.

## Machines that sleep, update or reboot

- **The person's Windows laptop:** Set the power plan to never sleep while plugged in, pause Windows Update or set active hours for the time of a batch, and give it a fixed address (a DHCP reservation on the router) or a resolvable name, since a home IP changes.
- **The local Mac during long local runs:** `caffeinate -dimsu <command>` keeps it awake for that command only.
- **Linux cloud machines:** Stop unattended upgrades during a batch (`sudo systemctl stop unattended-upgrades`), or bake the updates into the image, so a package upgrade or a restart prompt never interferes.
- **The Azure Windows VM:** Schedule updates outside batch times, and let it update when it starts between batches.
- **After any reboot:** Confirm the shutdown timer is armed again. A systemd unit re-arms it (see [AWS](aws.md#the-self-destruct-timer-on-ubuntu)).

## Flaky tests: prove the cause, never hide it

A test that fails sometimes is never retried until it passes, never loosened and never skipped.

1. **Reproduce under load on the batch machine.** Run the base commit's test many times, such as 30, while the machine is loaded with parallel builds or a CPU stress tool. Then run the fixed commit the same way. For example, a time-budget test that fails 30 of 30 under load on the base and passes 30 of 30 on the fix proves its cause. A fix whose base never failed under load stays an analysis, and the report says so plainly.
2. **Find tests that leave state behind.** Add a diagnostic patch, not landed, that logs the files a test still holds open when it ends or when its folder goes away. Check what the temporary folder holds after the run.
3. **Separate the tooling's own leftovers.** A tool can leave files in the temporary folder by itself, as `uv run` leaves a lock file. Run the tooling once with an empty `TMPDIR`, record what it makes alone, and count only what the tests add, as a written rule.

## Benchmarks on rented machines

- Cloud machines share hardware, so their timings are noisy, and spot machines of the same type can land on different CPUs. Compare relative numbers within one session on one machine. Repeat each measurement and report the median and the spread.
- Real GPU and device performance comes from real hardware: a rented GPU machine, a real phone in a device farm, or the person's own devices. Never from a simulator, an emulator, a software rasterizer or headless Chrome, whose GPU times measure the CPU.
- Record the context with every result: the GPU, the driver version, the OS version and the device model.
- Test the oldest supported hardware too. Older GPUs and systems have lower limits. For example, a first-generation Apple TV 4K's GPU allowed only texture indices 0 to 30, and a budget Mali phone had no GPU timers.

## Watch a batch without wasting time or tokens

- **The controller must outlive the agent's shell.** Start the batch controller as a background task of the agent client that notifies when it exits. A controller started with `&` in a shell that then ends, or killed by a tool's time limit, loses its job, and its machine runs on until the timer. Do not poll its output in a loop.
- Let the batch script itself sync results to the controller every minute, so the agent only reads local files.
- Check progress only when needed, by reading the `START` and `END` lines of the synced logs.
- Look at machine health (`free -g`, `df -h`, `uptime`) when attaching more work or when steps slow down.
- Write watch loops in bash, or in the Python of the batch scripts. The zsh shell does not split an unquoted variable into words, so a zsh loop over `$ids` that held several run ids ran once with one invalid id made of all of them. In zsh, use an array.
- Stop a watcher when its machine has no queued work. A watcher of an AI agent that wakes up only to report that nothing changed still spends the plan's usage (see [the agent's usage limit](agent-usage-limits.md#run-the-check-on-a-schedule)).

## Read the results and send them back

The batch summary gives, for each job:

- The steps that passed and the steps that failed;
- The first error of each failing log, with its file and line;
- The names of the tests that failed.

Each line of work gets its own part, with the log paths. Never paste whole logs into messages.

After every batch, the coordinator:

1. Reads the summary and the step logs of every job;
2. Records pass or fail per job, the failing tests, the duration, the cost, the cache hit rate, the measured durations for the next estimate and the deletion proof in the tracker, right away (see [the tracker procedure](tracker.md));
3. Sends each line of work its own findings in its own words, with the paths of the failing logs.

Tests stay strict: fix the root cause of a failure (see [flaky tests](#flaky-tests-prove-the-cause-never-hide-it)). An agent once loosened a test to get a pass, and the gate stopped meaning anything.

## Housekeeping on the controller

- Delete old results, bundles and scratch archives after they are reported. A bundle of a whole history can be over 100 MB.
- Keep one copy of each batch's summary in the tracker's 📜 Batch Log, and drop the bulky logs after a set retention, such as two weeks.
- Remove local worktrees and their build folders once their work has landed.

## Common mistakes

| Mistake | Fix |
| --- | --- |
| A prepared image lacked part of the toolchain, lld and llvm-ar for Clang builds, and every job failed in one second | Install the packages on the running machine and build a new prepared image, with the toolchain check that [AWS](aws.md#the-prepared-image-ami) gives. A job that fails within seconds points to the machine, not the code |
| The disk filled with parallel build trees | Size the disk for them, grow it online and rerun only the lost jobs ([disk](#disk-decides-it-too)) |
| Per-commit tests of an old branch failed at configure on every commit | Rebase the branch onto current main before the batch ([build first](#build-first-rent-second)) |
| The command `git bundle create` refused a raw commit hash, and the driver, whose stderr went to `/dev/null`, exited 0 with nothing done | Give each job a ref, and never hide stderr ([the batch runner](#the-batch-runner-reports-failures-honestly)) |
| A zsh watch loop queried one invalid run id made of the whole list | Use bash or an array ([watch a batch](#watch-a-batch-without-wasting-time-or-tokens)) |
| A cache read timed out against the bucket before any test ran | Infrastructure, not a test failure: rerun the failed jobs once the run ends ([CI and caches](ci-and-cache.md#keep-ci-fast-and-cheap)) |
| Watchers woke up only to report that nothing changed | Stop them when the machine has no queued work ([the agent's usage limit](agent-usage-limits.md#run-the-check-on-a-schedule)) |

## Sources

Checked on 2026-12-08: [git commit `--fixup`](https://git-scm.com/docs/git-commit), [git rebase `--autosquash`](https://git-scm.com/docs/git-rebase) and [working in small batches](https://dora.dev/capabilities/working-in-small-batches/). Checked on 2026-12-02: [bash pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) and the [zsh `SH_WORD_SPLIT` option](https://zsh.sourceforge.io/Doc/Release/Options.html). Checked on 2026-11-26: [git bundle](https://git-scm.com/docs/git-bundle), [git worktree](https://git-scm.com/docs/git-worktree), [Ninja manual](https://ninja-build.org/manual.html), [CMake JOB_POOLS](https://cmake.org/cmake/help/latest/prop_gbl/JOB_POOLS.html), [CMAKE_JOB_POOL_LINK](https://cmake.org/cmake/help/latest/variable/CMAKE_JOB_POOL_LINK.html) and [uv scripts](https://docs.astral.sh/uv/guides/scripts/). The failures, memory peaks and durations come from practice. See [sources](sources.md) for the full record.
