# A shared development machine for parallel lines of work

Read this when several lines of work build and test Linux code at the same time and the person's daily machine cannot serve them all. One large Linux machine holds a tree for every line, so each line builds and tests in minutes instead of waiting for the daily machine's lock, and the person's Mac keeps only the work that needs Apple platforms. Batches still carry the proofs that need fresh machines or special hardware: the per-commit or head proofs, the sanitizers, the GPU tests and the load tests (see [batches](batches.md)).

## When it fits

- Two or more lines of work, up to about four on one machine, need many Linux builds and tests a day. Four lines fit one large machine with enough compile jobs each for builds of minutes. A fifth line takes a second machine or waits, because more lines on one machine slow every line down.
- The daily machine's lock holds a queue of Linux work (see [local machines](local-machines.md#the-daily-machine-must-never-freeze)).
- The person agreed to the cost of a machine that runs while the lines work, which is usually a day or more, not a batch of a few hours.

The coordinator rents, extends and deletes the machine, as for every machine. Lines of work never rent, extend or delete it. They push their branches and run commands on it through the runner script below.

## Size it for every line at once

Every line builds at the same moment, so size the machine for the sum, from measured numbers (see [batches](batches.md#memory-decides-the-parallelism-not-the-cores)):

- **vCPUs:** The sum of the compile jobs of every line. Four lines at `-j 16` need 64 vCPUs.
- **Memory:** The sum of every line's compiles and link pool peaks, with about 15 % free.
- **Disk:** Lines × trees per line × the measured size of one tree, plus the local cache, logs and about 15 % free. For example, four lines with two trees of about 40 GB each need about 320 GB, so a 400 GB disk.
- **Fixed shares:** Each line gets a fixed `-j` and link pool from the runner script, so no line takes the whole machine. Lines that built with every core pushed one 16-vCPU machine to a load of about 50. With 4 lines on 16 vCPUs, each line gets 4 jobs.

An example size is a 64 vCPU, 128 GiB compute machine, such as `c8i.16xlarge` on AWS, which is twice the size and the price of the 32 vCPU batch example in [AWS](aws.md#the-linux-batch-machine). Check its price on the day.

Every tree comes from a pushed branch and the shared cache, so a reclaimed spot machine loses only build time and the commands in flight. But this machine runs for many hours with every line attached, and spot machines of one pool can be reclaimed at the same minute: two spot machines in one region went together, after about 1 hour and about 9.5 hours, with the work of several lines on them. So rent it on-demand, or spread several spot machines over zones and machine types, and price both in the plan (see [spot and long shared rounds](batches.md#spot-and-long-shared-rounds)). Sync each line's logs every minute either way.

## Lay out the machine

- **One clone and one tree per line.** Clone the repository once, such as `~/repo`, and give each line a git worktree of its own, such as `~/lines/<line>`, made with `git -C ~/repo worktree add --detach ~/lines/<line> origin/<branch>`. Each line's build folders sit inside its own tree, so lines never share or overwrite a build folder.
- **One shared compiler cache.** Point every line at the remote bucket of [CI and caches](ci-and-cache.md#the-remote-compiler-cache) and run one sccache server whose `SCCACHE_BASEDIRS` lists every line's tree root, so the lines share each other's objects. The server reads that list when it starts, so a new line restarts the server between builds.
- **No credentials on disk.** The cache credentials come on the SSH input of every command, as below. The machine holds no cloud keys and no personal sign-ins.
- **The person's Mac keeps Apple work.** Linux builds, Linux tests and Docker runs of every line go to this machine, so the Mac's lock serves only what needs Apple platforms.

## The runner script

Agents never log in to type commands. Each line pushes its branch, then runs one small runner script on the machine over SSH. The coordinator writes the script once, in Python run with uv, and copies it to the machine at launch. It does these steps in order:

1. **Read the cache credentials** from its input, one per line, with `IFS= read -r` in a shell or `sys.stdin.readline()` in Python. They never appear as arguments, so they stay out of the process list, and they never go to a file.
2. **Fetch the line's branch into the line's tree:** `git -C ~/lines/<line> fetch origin <branch>`, then `git -C ~/lines/<line> checkout --detach --force FETCH_HEAD`. Only pushed work reaches the machine, so a run always matches what the remote holds.
3. **Run the command inside the tree,** with the line's `-j` and link pool and with the credentials only in the command's environment.
4. **Report honestly.** In the foreground, the script prints the command's output and exits with its status. In the background, it starts the command in a new session, writes its output to `~/logs/<line>/<name>.log`, ends that log with the line `EXIT <status>` when the command ends, and returns at once. A log without an `EXIT` line means the command still runs or the machine stopped.

A foreground build, sent from the controller where the line's agent works:

```bash
printf '%s\n%s\n' "$PROJECT_R2_KEY_ID" "$PROJECT_R2_SECRET" | ssh -i ~/.ssh/<project>-batch-<session> -o IdentitiesOnly=yes -o UserKnownHostsFile=~/.ssh/<project>-batch-<session>.known_hosts -o StrictHostKeyChecking=accept-new -o BatchMode=yes batch@<host> 'uv run ~/line-run.py --line physics --branch physics-joints -- ninja -C build/clang -k 0'
```

A long test run in the background, then a look at its end:

```bash
printf '%s\n%s\n' "$PROJECT_R2_KEY_ID" "$PROJECT_R2_SECRET" | ssh <the same options> batch@<host> 'uv run ~/line-run.py --line physics --branch physics-joints --background tests -- ctest --test-dir build/clang --output-on-failure'
ssh <the same options> batch@<host> 'tail -n 1 ~/logs/physics/tests.log'
```

The second command prints `EXIT 0` once the tests passed. Read the whole log of any status other than 0 before deciding what failed.

## Gates on the development machine

Incremental builds in a line's tree serve the line's daily iteration, because a checkout gives every changed file a new time and Ninja rebuilds what changed. The gate of a block still builds in a fresh tree, as [fresh trees](batches.md#fresh-trees-or-the-gate-is-a-lie) requires: the runner adds a worktree for the gate, such as `~/gates/<line>-<commit>`, builds there with the shared cache, keeps the logs and deletes the tree and its build folder when the gate ends.

Tests with wall-clock bounds on software rasterizers, such as headless browsers and software Vulkan or OpenGL, run one at a time under a lock of their own, such as `flock ~/locks/rasterizer.lock <command>`, because compiles of the other lines slow them past their bounds (see [Linux GPU and browsers](linux-gpu-and-browsers.md#tests-with-time-bounds-under-load)).

## Keep it running while lines work, then end it

- **The timer.** The machine has a self-destruct timer like every rented machine (see [safety and cleanup](safety-and-cleanup.md#the-self-destruct-timer)). The coordinator extends it with `sudo shutdown -h +<minutes>` while lines still work, and records each new end in the tracker. A line that needs more time asks the coordinator.
- **Room before a new line.** Before a line joins, check `df -h`, `free -g` and `uptime`, and add the line only when its trees, compile jobs and link pool fit.
- **Watch the load.** Read `uptime` at every check. When the load stays well above the vCPUs, open a second machine for the next lines before a line starves, instead of adding them here.
- **Cleanup inside.** A line that lands its work removes its tree and build folders with `git -C ~/repo worktree remove --force ~/lines/<line>`, so the disk holds only the lines that still work.
- **The end.** When the last line ends, the coordinator copies the logs it still needs, deletes the machine and proves it with a listing (see [safety and cleanup](safety-and-cleanup.md#delete-everything-and-prove-it)). A machine whose lines ended never waits for work that might come.
- **The tracker.** The machine has one 🏃 Running Now row, whose "what it runs" lists the lines, and its "ends at" follows every extension (see [the tracker procedure](tracker.md)).

## Sources

Checked on 2026-12-14: [git worktree](https://git-scm.com/docs/git-worktree), [git fetch](https://git-scm.com/docs/git-fetch), [sccache configuration](https://github.com/mozilla/sccache/blob/main/docs/Configuration.md), [flock](https://man7.org/linux/man-pages/man1/flock.1.html) and the `IdentitiesOnly` option of [ssh_config](https://man.openbsd.org/ssh_config). See [sources](sources.md) for the full record.
