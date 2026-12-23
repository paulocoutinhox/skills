---
name: cloud-batch
description: Plan and run builds and tests on the right machines, fast and within a budget, across free CI, the person's own machines, Xcode Cloud, AWS, Azure, Google Cloud, Scaleway cloud Macs, NoMac virtual Macs by the minute, AWS Device Farm and Google Device Run, with simulators, emulators and real devices for Android, iOS, iPadOS, tvOS, visionOS, macOS, Mac Catalyst, Windows, Linux GPUs and browsers. Use to choose machines, group work from several people or agents into shared batches, register a rented machine as a self-hosted CI runner when hosted queues hold gates back, set up caches and credentials, estimate and track spend, run batches with honest results, delete every cloud resource and prove it, keep an optional Markdown tracker, and watch the AI coding agent's own plan usage limit so a session never stops with machines left running.
license: MIT
---

# Cloud Batch

Run every build and test on a machine of its own platform, in shared batches, at the lowest cost that still gives real evidence. Each rule keeps its reason, which helps with edge cases.

This skill is descriptive. It explains how to plan, which native commands to use, and how to write the person's launch, batch, sync and cleanup scripts. It bundles no runnable helper. Scripts written for the person use Python run with uv, so the same scripts work on macOS, Linux and Windows controllers. Commands that must run in a shell, such as Xcode Cloud's `ci_scripts`, stay short native commands.

Terms used throughout:

- A **line of work** is one person or agent working on one task.
- The **coordinator** is the one person or agent who owns the plan, the batches, the spend and the cloud credentials.
- The **controller** is the machine the coordinator drives batches from, usually the person's own computer.
- The **batch line** is the coordinator's regular run of shared batches, once or twice a day.
- A **gate** is a check that must pass before work lands.
- A **block of work** is a set of 5 to 10 related tasks that a line of work implements, gates and lands together, one commit per task.
- **The lock** is the single build slot of the person's daily machine (see [local machines](references/local-machines.md)).

This skill decides where and how builds and tests run, what they cost, and how the machines are cleaned up. It is not for:

- Deciding which test cases to write, which belongs to test design;
- Store release, TestFlight distribution or publishing;
- Production deployment or long-running servers;
- A single quick check that the local machine can run in minutes, which needs no batch.

## What the person decides

The person decides spending beyond the plan, credentials, account resources (budgets, buckets, secrets, quotas, service accounts), renting a cloud Mac, anything that cannot be undone and how to respond to real platform limits. For those, give simple options, each with its cost.

Within an agreed plan, the agent does the rest alone: launch, run, collect, report and delete. It also decides technical defaults by following how the leading tools do it, such as the machine size, the zone, the order of steps or the fix of a script bug, and states its choice.

Never create secrets, buckets, tokens, budgets, quota requests or accounts before the person says to, because a resource made without that go can land in the wrong project. The agent never changes an account quota itself: it files a request only with the person's go, and a quota that only the provider's console raises is the person's to raise. Each project has its own credentials and buckets and never shares them.

## Workflow

1. **Interview.** Read the person's stated rules, then ask the open questions of [the interview](references/interview-and-plan.md#the-interview) in one message: platforms, own machines and devices, cloud accounts and quotas, budget and hard limits, lines of work in parallel, tracker, controller OS, public or private repositories and CI minutes, regions, report language and time zone, Apple services for Xcode Cloud, Preview terms for Google Device Run, and the stop threshold of the agent's plan with its warning and closing marks.
2. **Check the controller.** Install the tools and check every credential with read-only commands, following [the controller setup](references/controller-setup.md). Stop until every check passes. No batch starts with an unchecked credential.
3. **Plan.** Fill [the batch plan](assets/batch-plan.md): which machine runs what, what a batch proves (every commit or the head), whether parallel lines share a development machine, whether a rented machine also takes queued CI jobs as a self-hosted runner, the device matrix, the batch schedule, the caches, the credentials, the cost per batch and per month, the quota requests and the cleanup checks. If the person wants the tracker, create it now from [the template](assets/cloud-tracker.md), so every later event lands in it.
4. **Write the scripts.** Launch, batch runner, sync and delete scripts for the chosen providers, following [batches](references/batches.md), [safety and cleanup](references/safety-and-cleanup.md) and the provider reference.
5. **Prepare before renting.** Build bundles and dry-run them locally. A paid machine never waits while someone writes a script.
6. **Estimate and check the budget.** Price per hour × hours × machines, plus storage, public IPs, transfer and per-call charges. Check the month's spend. Above the daily allowance, send the estimate and wait for a go. Read the agent's usage too: past the closing mark, launch nothing.
7. **Run.** Launch with a self-destruct timer that terminates the machine, sized for everything that will attach. Start the batch controller as a background task that notifies when it exits. Run all jobs in parallel where vCPUs and memory allow, and sync results every minute. Read the agent's usage on a schedule, such as every 30 minutes (see [the agent's usage limit](#the-agents-usage-limit)).
8. **Collect and report.** Read the logs, not only the summary. Send each line of work its own findings.
9. **Delete and prove.** Delete everything the session created, then list by tag and fail if anything is left.
10. **Track.** Keep the tracker, created at step 3, titled `# ☁️ Cloud Tracker` with every section title as the template writes it (each word capitalized), the 📊 Overview right under the title and the 📋 Rules and 🚦 Legend at the end, and follow [the tracker procedure](references/tracker.md). Every change of state (a launch, a timer extension, an attach, a run or build that starts or ends, a spend check, a quota answer, a deletion, a leftover) updates the file right after the action, before the report and before the next action. Start every row of a table with a Status column with its status emoji from the legend (🟢 good, 🟡 waiting, 🟠 attention, 🔴 problem, ⚪ idle, 🔵 planned), mark each service's cost by how much of its share is spent, and keep one section per service and one row per platform. Never write sensitive data in the tracker: no credentials, IPs, host names, signed URLs, device serials, personal data, account ids or private paths.

## Right machine for each check

Windows code builds on Windows, Linux on Linux, Apple code on a Mac. No cross-compiled stand-ins, such as MinGW or clang-cl on Linux in place of MSVC, because they hit toolchain gaps and are not the real build.

Cheapest first:

1. **Free CI.** For a public repository, GitHub-hosted Linux, Windows and macOS runners cost nothing, so each line of work gates its branch with a full CI run started by hand (`gh workflow run <workflow> --ref <branch>`, no pull request). Xcode Cloud's included hours join them. Their concurrency is limited, so runs of several lines queue.
2. **The person's own machines.** The daily machine's build lock is usually the bottleneck: measure its queue, and keep it for work only that machine can do.
3. **Spot Linux,** for what CI does not run and for every Linux or Docker check that would wait for the lock.
4. **A prepared, deallocated Windows VM,** then **GPU machines.**
5. **A virtual Mac by the minute,** such as a NoMac session, for short Apple-only work that needs no real GPU: compile checks, Apple-only compile fixes and iOS simulator tests. It is a third party's machine, so it gets only public code and pushed branches, never a secret, and never serves as a CI runner. See [NoMac](references/nomac.md).
6. **A bare-metal cloud Mac,** a rare planned day, from the cheapest provider with stock, with a fallback, for a day of Apple work or for GPU, tvOS, visionOS and CarPlay checks. Every provider that rents a whole Mac bills at least 24 hours, because Apple's license requires it.

When hosted jobs of one kind queue for hours, such as macOS jobs behind the hosted macOS limit, a machine the plan already rents can take them as a self-hosted runner, but only in runs started by hand and with the person's go, since GitHub advises against self-hosted runners on public repositories. [Self-hosted runners](references/self-hosted-runners.md) has the routing, the security rules, the setup per OS and the teardown.

Device labs are only for what real hardware alone shows. [Interview and plan](references/interview-and-plan.md) has the full order, sizing, estimates and a worked example. [Budget and quotas](references/budget-and-quotas.md#cloud-macs-cheapest-first) compares the cloud Mac prices.

## Batches, never one task per machine

Never rent a machine for one check. Gather everything that needs that kind of machine and run it in one session. Where free CI is the main gate, a paid batch keeps only what CI does not run: the proof of each line at the level the person chose, a second compiler over a line, sanitizers over a line, GPU tests, benchmarks and load tests. Startup overhead is minutes per launch, so one large shared machine beats several small ones.

**The person chooses what a batch proves.** By default, every commit of a line builds and passes alone. When the free CI full matrix already gates each line as a whole, the batch can test only the head of each line, which roughly halves its time and cost. The trade is that an intermediate commit that breaks alone shows only when someone checks it out, bisects or cherry-picks it. The plan records the choice. [Batches](references/batches.md#choose-what-the-batch-proves) has the levels.

**A rented machine never sits idle, not even a minute.** The person pays for every hour, and idle paid time is the most common waste. Queue the work before the machine is ready, keep a backlog of useful work for each kind of machine (per-commit gates, second compilers, sanitizers, GPU tests, benchmarks, simulator and UI tests, app builds), and start the next job the moment one ends. A machine with a minimum lease, such as a cloud Mac billed for 24 hours, runs work for its whole lease. A machine without a lease is deleted once its backlog is empty, and the deletion is proven. [Batches](references/batches.md#a-rented-machine-never-sits-idle) has the details.

**Work in blocks of 5 to 10 tasks.** A line of work implements every task of a block first, then compiles everything once and runs the whole test and check set once, instead of a build and a test run after each task. It fixes each failure in the commit that caused it and runs the gates once more. The batch then proves the block at the level the person chose, and the block takes one share of a batch machine and one full CI run. Startup, toolchains, cache warm-up, CI queues and machine launches are then paid once per block. Keep a block under 10 tasks, and smaller when its tasks touch the same files or a failed gate costs hours. [Batches](references/batches.md#work-in-blocks-of-5-to-10-tasks) has the sizing and an example.

Lines of work never rent machines. Each one leaves a bundle folder (a git bundle, a `run.py` with every step and [a README](assets/bundle-readme.md) with the exact command), and one coordinator runs the shared batch line once or twice a day. Lines of work keep working while a batch runs.

**A shared development machine for parallel lines.** When up to about four lines of work build and test Linux code at the same time, the coordinator can rent one large Linux machine for all of them, with one git worktree per line at the head of its pushed branch and one shared compiler cache, while the person's Mac keeps only what needs Apple platforms. Lines push their branch and run each command through one small runner script, in the foreground or in the background with a log that ends with an `EXIT` line, with the cache credentials on the SSH input. The machine is sized for every line at once, its timer is extended while lines work, and it is deleted when they end. [The development machine](references/development-machine.md) has the layout, the runner script and the sizing.

The rules that keep batch results true:

- **Fresh trees.** Each commit builds in a fresh worktree, clone or archive, in a build folder only that commit used, because an `rsync -a` onto an old build folder keeps old timestamps, Ninja rebuilds nothing, and the gate passes on old objects.
- **Absolute bundle paths.** `git -C repo fetch <relative path>` resolves the path inside `repo` and fails, so every bundle path is made absolute.
- **Honest exit status.** The runner exits non-zero when any step failed, and nothing hides stderr or pipes a status through `tail`. A script that ends with `echo` or `grep` reports failures as PASS, and a driver whose stderr goes to `/dev/null` can exit 0 with nothing done.
- **Every error in one run.** Keep going after a failed step and build with `ninja -k 0`, so one paid run reports everything.
- **Memory and disk decide parallelism.** Too many compile jobs or sanitizer links in parallel run a machine out of memory, and parallel Debug trees fill a disk, so every job that writes next fails. Size a link pool from measured peaks and the disk from the size of a tree. With several bundles on one machine, the compile jobs of every job together stay within the vCPUs, their link pools within memory and their trees within the disk. Every job removes its build folder when it ends and keeps only its logs and results.
- **Load tests alone.** A stress run that pins every CPU on purpose makes the timing and allocation tests of other jobs flaky, so it runs on a small machine of its own.
- **Time-bound tests one at a time.** Tests with wall-clock bounds on software rasterizers, such as headless browsers and software Vulkan or OpenGL, fail when compiles saturate the machine. They run one at a time under a lock of their own, and a timeout under load is investigated at its root, never retried or loosened.
- **Pinned tools travel with the bundle.** Release downloads can fail for hours while the status page shows no problem. The controller downloads each pinned tool once, checks its SHA-256 and ships it next to the bundle. A rerun is right only for a failed infrastructure download, never for a test.
- **Bisect with the base first.** When a check fails on a line, run it at the base first. If the base fails too, the problem belongs to another owner and the line is not blocked. Delete the machine once the remaining steps no longer matter.
- **Sync every minute.** A spot machine can be reclaimed at any time, and every unsynced result goes with it.
- **A long shared round is not a spot job.** Spot machines in one zone can be reclaimed at the same minute, with the work of every line attached to them. For a round of many hours that several lines attach to, rent on-demand, or spread spot machines over zones and types, and compare the two costs in the plan. [Batches](references/batches.md#spot-and-long-shared-rounds) has the choice.
- **Cap each line's compile jobs.** Lines that each take every core push the load far past the vCPUs, such as a load of 50 on 16 vCPUs, and every line slows down. Give each line a share, such as 4 jobs each when 4 lines share 16 vCPUs, watch the load, and open a second machine before a line starves.
- **Keep partial results.** Before deleting a machine that failed for a reason of infrastructure, copy the summary of its finished steps, then rerun only the steps that did not pass on a new machine, from a job list made from that summary.
- **No early delete.** A batch that deletes its machine when its own jobs end kills the runs attached to it. Wait until no runner is left, or launch with a keep option and let the coordinator delete.
- **Results come with their logs.** A background watcher's or an agent's report of a result counts only with its log. Read the logs of every failing job before deciding what failed.
- **Strict tests.** Never loosen a test, change its workload, retry it until it passes or skip it to get a pass. Fix the root cause, and prove a flaky test's cause under load.

[Batches](references/batches.md) has the runner example, link pools, attaching work, flaky tests, benchmarks and watching a batch. [CI and caches](references/ci-and-cache.md) covers keeping CI small and the remote compiler cache.

## Briefs for lines of work

A line of work that an agent runs gets a brief from the coordinator. Every brief says:

- **Wait inside the turn.** An agent that ends its turn to wait for a background notification never wakes up, because a notification reaches only a live turn. Lines wait with bounded polling loops, such as a check of a run every few minutes up to a deadline, inside the same turn.
- **Hand back early.** Before its context runs out, a line hands back its exact state: its commits, what passed with log paths, what runs and where, and the next step.
- **Scripts prepare their own devices.** A check script boots its emulator or simulator, waits for boot completion with a bound, runs, then shuts it down, so a rerun never depends on a device left running.

The coordinator resumes any line that stopped in the middle of a wait. [Interview and plan](references/interview-and-plan.md#coordinate-many-lines-of-work) has the full list.

## Safety, credentials and cleanup

These rules are not negotiable:

- Keys live where they normally live: environment variables in the shell profile (`~/.zshrc`, `~/.bashrc`, or the user environment variables on Windows), SSH keys in `~/.ssh`, and the standard `gcloud auth login` and `az login`. They go nowhere else: no script, log, repository, image, tracker, memory or chat message. The agent loads the profile inside each command, because an agent's shell snapshot can hold stale, expired keys.
- Login is by SSH key. AWS sessions use a fresh key pair (ed25519 for Linux, RSA for Windows), saved in `~/.ssh` under the session's name and deleted with the session. Every batch SSH command passes `-o IdentitiesOnly=yes` with the session key, because an SSH agent that offers many keys makes servers refuse the connection after too many authentication failures. A password is a last resort for a machine that cannot take a key, and it never goes on a command line. The one exception is the random, single-use admin password that `az vm create` takes, which the setup replaces at once.
- The firewall opens SSH only from the caller's current address as a `/32`, and the rule goes when the batch ends. Where a provider documents no firewall, as for Scaleway's Mac minis, the plan says so and keeps the session short.
- Every resource carries one tag or label, such as `<project>-batch=<session>`. Listings and deletions use that tag, and nothing else is touched. Where a resource takes no tag, as Scaleway's Mac minis, its name `<project>-batch-<session>` and a project of its own for batches do that job.
- Every rented machine has a self-destruct timer that terminates it, not only stops it, so a dead session leaves no machine. Size it for everything that will attach, with a margin, since attaching work does not move it. A cloud Mac cannot end before its 24-hour lease: schedule its deletion where the provider offers it, as Scaleway does, or record its planned release, as for an AWS host, and prove the end.
- Every session ends with a deletion and a listing that proves nothing is left. The cleanup script exits non-zero if anything remains.
- When the AWS CLI uses keys from the environment, `unset AWS_PROFILE`, because an empty value fails with "The config profile () could not be found".
- Never weaken a machine's security to make a batch faster, such as by turning off Defender.

[Safety and cleanup](references/safety-and-cleanup.md) has the details and a cleanup-proof example. [Controller setup](references/controller-setup.md) has where variables live, the tools to install on macOS, Linux and Windows, least-privilege roles and the check commands for each provider.

## Budget

Ask for the hard monthly limit and split it per provider. Every day, and before every batch, read the month's spend from each provider's billing data, add only what it does not hold yet, and compare its machine hours with the log of sessions. A sum of your own batch estimates leaves out tax, disks, transfer and unlogged sessions, so it is never the month's figure. Report the spend each day. Stop when a share runs out. Every batch has an estimate before it starts. Budget alerts only warn, and they arrive late, so the check before every batch is what keeps spend inside the limit. Each AWS Cost Explorer API call costs money, so call it a few times a day at most. Without a monthly limit from the person, plan and estimate, but launch nothing paid. [Budget and quotas](references/budget-and-quotas.md) has the bill of each provider, the check against the log, the report, hidden costs, alarms, quotas and licensing.

## The agent's usage limit

The agent's plan is a resource like the budget. A session that runs out of plan while cloud machines run leaves them unwatched, and the person has to shut them down by hand without knowing what they were doing.

- The person sets a stop threshold, such as 97 % of the weekly limit, so they can switch to another account or plan and resume.
- The coordinator reads the usage itself on a schedule, such as every 30 minutes, and before every launch and attach. It warns the person at a lower mark, such as 90 %, starts closing at a closing mark, such as 95 %, and stops before the threshold.
- Closing means: the handoff file is current, as it is at all times, every hourly-billed machine is deleted and proven, a machine with a minimum lease, such as a cloud Mac, stays only with its deletion step and deadline in the handoff and its own scheduled deletion where the provider offers one, and the person hears about it right before the stop.
- Every machine has a timer that terminates it from launch, so a stop in the middle of a turn never leaves anything running unwatched. A session scheduler, such as Claude Code's scheduled tasks, dies with the session, so it never replaces the timers.
- In Claude Code, `claude -p "/usage"` run from a scratch folder prints the weekly percentage without a request to the model.

[The agent's usage limit](references/agent-usage-limits.md) has the closing steps, the commands of each agent client, a check script and how to schedule it.

## Providers

| Provider | Reference | Main use |
| --- | --- | --- |
| AWS EC2 | [AWS](references/aws.md) | Spot Linux batches, GPU Linux and Windows, Mac hosts |
| AWS Device Farm | [Device Farm](references/device-farm.md) | Real phones across GPU families, Android emulators, iOS simulators |
| Azure | [Azure](references/azure.md) | A persistent Windows GPU VM, Linux GPU, spot |
| Google Cloud Compute Engine | [Google Cloud](references/google-cloud.md) | Spot Linux, GPU and Windows Server VMs |
| Scaleway | [Scaleway](references/scaleway.md) | Mac minis on Apple silicon, the cheapest bare-metal cloud Mac |
| NoMac | [NoMac](references/nomac.md) | Virtual Macs by the minute through an HTTP API, for short Apple-only work |
| Xcode Cloud | [Xcode Cloud](references/xcode-cloud.md) | Apple builds and simulator tests |
| GitHub-hosted runners | [CI and caches](references/ci-and-cache.md#free-ci-as-the-main-gate) | The main gate, free for public repositories |
| GitHub self-hosted runners | [Self-hosted runners](references/self-hosted-runners.md) | Queued CI jobs on a machine the plan already rents |
| Google Device Run | [Google Device Run](references/google-device-run.md) | Android and iOS devices, in Preview |
| The person's own machines | [Local machines](references/local-machines.md) | Work only they can do, under the lock |

## Devices, simulators, emulators and browsers

Every check is automatic: no step asks the person to tap, wake a device or report what they saw. Simulators, emulators and browsers carry the checks. A physical device runs only what they cannot show, such as real sensors, real GPU behavior and signing. Always name the device (`--device <udid>`, `adb -s <serial>`), because a tool that picks "the only connected device" can run tests on the person's personal phone.

Read [device testing](references/device-testing.md) first, then the platform reference:

- [Apple platforms](references/apple-platforms.md): iOS, iPadOS, tvOS and visionOS simulators, real devices, macOS and Mac Catalyst UI tests.
- [Android emulator](references/android-emulator.md): KVM, headless start, rotation, keyboard, permission dialogs, process death.
- [AWS Device Farm](references/device-farm.md): GPU vendor coverage, self-cleaning runs, custom environments.
- [Google Device Run](references/google-device-run.md): Google's device lab for Android and iOS, in Preview.
- [Xcode Cloud](references/xcode-cloud.md): Apple simulator tests in Apple's CI, with no physical devices.
- [Windows desktop tests](references/windows-desktop.md): Autologon, scheduled tasks in the signed-in session, input methods, GPU drivers.
- [Linux GPU and browsers](references/linux-gpu-and-browsers.md): NVIDIA and AMD drivers, Wayland, software rasterizers, headless Chrome.

No researched cloud rents an Apple TV, an Apple Vision Pro or an Apple Watch. Mark that in the plan.

## Other mistakes to avoid

Every plan keeps these fixes:

| Mistake | Fix |
| --- | --- |
| The shutdown timer is too short for work added later | Attaching does not move it, so size it for everything that will attach, extend it before an attach that does not fit, or launch a new session |
| A batch controller started with `&` dies with the agent's shell, or with a tool's time limit | Start it as a background task that notifies when it exits |
| A job copies its pinned archive onto itself and fails with "are the same file" | Use the shipped file in place when the job runs in the bundle folder |
| The local disk fills up with finished build folders | Delete them, and check 30 GB free before big builds |
| The local lock queue is full of work that could run in the cloud | Measure the queue, and move Linux Docker runs and load tests to the cloud Linux machine |
| Tests run at every commit of a line on a slow Windows machine | Build each commit alone and test only the head, which CI also tests |
| Attached lines fill the disk of a running batch machine | Every job removes its build folder when it ends, the batch script takes the disk size, and an attach checks free disk and memory first |
| SSH fails with "Too many authentication failures" | Pass `-o IdentitiesOnly=yes` with the session key |
| Worktrees, notes or batch tools in the system temp folder disappear after a few days | Keep them in durable folders, and commit work in progress before any pause |
| A headless browser hung, and the CI job waited for its 6-hour limit | Give every CI step a `timeout-minutes`, bound every wait of the tool, and end only the browser ([Linux GPU and browsers](references/linux-gpu-and-browsers.md#browsers)) |
| Another project launched its app on the simulator a test used | Pass the exact device ID every time, and give each line its own simulator ([device testing](references/device-testing.md#the-persons-own-devices)) |
| A routing variable left some jobs queued on hosted runners | It moves only the jobs that read it. Audit the `runs-on` of every job ([self-hosted runners](references/self-hosted-runners.md#9-route-the-jobs)) |

## Work that outlives one session

Long work outlives an agent's context. Keep state in files outside the repository, in durable folders, never under the system temp folder, which the operating system cleans after a few days (see [local machines](references/local-machines.md#durable-folders-for-agents)). Commit work in progress before any pause. A new session then resumes without redoing work:

- Each line of work keeps a short state file: its commits and their hashes, what passed and where with log paths, what is open and the next step.
- The coordinator keeps one handoff file: the running machines, the pending batches and the spend. The tracker can serve as that file.
- A new session reads these files first, then checks the tracker against the real state with read-only listings before acting (see [the tracker procedure](references/tracker.md#resume-a-session-from-it)).

Keep the handoff file current at every substantial step, not only at the end, because a session can stop at its usage limit at any moment (see [the agent's usage limit](#the-agents-usage-limit)).

Record every rule the person states, such as the budget, "a Mac one day a month", "never touch my phone" or the usage threshold, where the agent client keeps lasting preferences, and read those rules before planning.

## Errors and partial work

- **Expired or refused credentials** ("ExpiredToken", "AuthorizationFailed", "invalid_grant"): stop the batch, tell the person which variable or sign-in to renew, and never retry in a loop or ask for the secret in the chat.
- **A failure of infrastructure,** such as a failed release download of a pinned tool or a cache read that timed out before any test ran: rerun that step or job once the cause is gone, or ship the tool from the controller. Never rerun a failed test to get a pass.
- **A pinned tool whose release was rebuilt under the same version:** The old pin's hashes stop matching, so fresh machines cannot download it. Land the new pin first, and until it lands give fresh batch machines a build of the pinned commit from source ([CI and caches](references/ci-and-cache.md#a-release-rebuilt-under-the-same-version)).
- **No capacity, no quota or no stock:** Move to the next zone, or for a cloud Mac to the fallback provider. Fall back to on-demand only if the new estimate still fits the daily allowance, and otherwise send the new estimate and wait for a go. File a quota request when the person agrees.
- **No cloud Mac anywhere:** Cloud Mac stock can run out in every zone of every provider. Watch the stock on a timer from a background task. When stock appears but a quota of zero blocks the order, stop and tell the person which quota to raise in the provider's console.
- **An interrupted create:** When a launch, an upload or a scheduled run times out or its answer is lost, list by the session tag (or the project's runs) before trying again. The first request may have worked, and a second one would bill twice.
- **A lost machine:** Check its state with the provider. Copy the summary of the finished steps, report them, and rerun only the steps that did not pass, on a new machine, from a job list made from that summary.
- **A tool or account that is missing:** Write the plan, the scripts and the estimates, mark the runs as not done, and name the exact missing tool, sign-in or quota. Never report a run that did not happen.
- **A cleanup listing that is not empty:** Retry the deletion of what is left, record it in the tracker's 🧹 Open Cleanup Items, and tell the person until it is gone.
- **The agent's usage reaches the closing mark:** Launch and attach nothing, follow [the closing steps](references/agent-usage-limits.md#closing-steps), and tell the person before stopping.
- **The usage check fails or times out:** Treat the usage as unknown, never as low. Read it with the interactive command or ask the person, and launch nothing until it is known.
- **A platform limit, such as no rentable Apple TV:** Stop and give the person simple options, each with its cost. Never change direction alone.

## Done means

- Each check ran on its own platform, from a fresh tree, with every step's real status.
- The coordinator read the logs and sent each line of work its findings, with log paths.
- Every cloud resource of the session is deleted and a listing proved it, or the open items are in the report.
- The spend, the share left and the cache hit rate are reported.
- The agent's usage was read on schedule and the session stopped before the person's threshold, with the handoff current and every machine left behind holding a timer and a written end.
- The tracker, if used, matches the real state: its `Last updated` time comes after the last action, nothing ended still shows as running, and its Overview agrees with its sections.

Do not claim that a run happened, that a device was used or that something was deleted without the command output that shows it.

## Resources

| Read | When |
| --- | --- |
| [Interview and plan](references/interview-and-plan.md) | Starting a setup: questions, machine order, sizing, estimates, budget split, reports, worked example |
| [Controller setup](references/controller-setup.md) | First run on a controller, or a credential failure: tools, keys, roles and checks per OS and provider |
| [Batches](references/batches.md) | Designing a batch: what it proves, blocks of 5 to 10 tasks, bundles, dry runs, fresh trees, the step runner, memory and disk, sync, partial results, attaching work, load tests, bisecting, flaky tests, benchmarks |
| [The development machine](references/development-machine.md) | Several lines of work build and test Linux code at once: one shared machine, a tree per line, one compiler cache, the runner script, sizing, timer and end |
| [The agent's usage limit](references/agent-usage-limits.md) | At the start of each session and whenever the usage check crosses a mark: marks, closing steps, the command of each agent client, the check script and its schedule |
| [Safety and cleanup](references/safety-and-cleanup.md) | Writing launch and delete scripts: SSH access, tags, timers, proof of deletion, hidden costs |
| [Budget and quotas](references/budget-and-quotas.md) | Every day, before every batch and when asking for quotas: the real bill of each provider, the check against the log, the spend report, alerts, billing terms, spot, licensing, free options |
| [CI and caches](references/ci-and-cache.md) | Making free CI the main gate, setting up sccache, keeping CI small and shipping pinned tools |
| [Self-hosted runners](references/self-hosted-runners.md) | Hosted CI jobs queue for hours, or a rented machine has idle paid time: security on a public repository, a checklist that sets a runner machine up right the first time on macOS, Linux and Windows, routing, restarts, teardown and common mistakes |
| [Xcode Cloud](references/xcode-cloud.md) | Apple builds and simulator tests in Apple's own CI, started by hand or through the App Store Connect API |
| [Google Device Run](references/google-device-run.md) | Google's device lab for Android and iOS, in Preview |
| [AWS](references/aws.md), [Azure](references/azure.md), [Google Cloud](references/google-cloud.md), [Scaleway](references/scaleway.md), [NoMac](references/nomac.md) | Using that provider's machines |
| [Local machines](references/local-machines.md) | Using the person's daily machine, a laptop or a spare machine |
| [Device testing](references/device-testing.md) | Before any run on a simulator, emulator, browser or device |
| [Apple platforms](references/apple-platforms.md), [Android emulator](references/android-emulator.md), [Device Farm](references/device-farm.md), [Windows desktop tests](references/windows-desktop.md), [Linux GPU and browsers](references/linux-gpu-and-browsers.md) | The platform the run targets |
| [Tracker](references/tracker.md) | Creating the tracker, and before every change to it: which event changes which section, emojis, cost, example day |
| [Sources](references/sources.md) | Where each fact comes from, its date and the open limits |
| [Batch Plan](assets/batch-plan.md), [Bundle README](assets/bundle-readme.md), [Cloud Tracker](assets/cloud-tracker.md) | Templates to copy and fill |

Prices and limits in the references were checked on the dates in [the sources](references/sources.md). Check them again before a real spend. See the [license](LICENSE.md).
