# Interview, plan, estimates and reporting

Read this at the start of a new setup, when the person's machines, accounts or budget change, and before each report. Use [the batch plan template](../assets/batch-plan.md) for the plan.

## The interview

Ask everything in one short message, grouped as below. Skip any question that the repository, its CI files, the person's stated rules or an earlier answer already settles. Usually only a few questions remain.

1. **Platforms:** which of Linux, Windows, macOS, Mac Catalyst, iOS, iPadOS, tvOS, visionOS, Android and web to build and test, and whether any check needs a GPU, an emulator or a desktop session.
2. **Own machines:** for each one, the cores, memory, free disk, OS and CPU kind (x86-64 or arm64), and whether it is the person's daily work machine or a spare one.
3. **Own devices:** which phones, tablets, TVs or headsets may be used for tests, by role. A device of daily use is never used.
4. **Cloud accounts:** AWS, Azure, Google Cloud, Scaleway, NoMac or none, the regions they prefer, and the quotas they know of.
5. **Budget:** the hard monthly limit, and any rule such as "a Mac at most one day a month".
6. **Parallel work:** how many lines of work (people or agents) run at the same time, and what a batch proves for each line: every commit alone, or the head only when free CI gates each line as a whole (see [choose what the batch proves](batches.md#choose-what-the-batch-proves)).
7. **Tracker:** whether they want the Markdown tracker, and where to keep it.
8. **Controller:** the OS of the machine that drives the batches (macOS, Linux or Windows), and whether the agent should act alone with credentials in environment variables.
9. **Repositories and CI:** whether the repositories are public or private, which CI exists today, and how many free minutes it gives. A public repository on GitHub gets free Linux, Windows and macOS runners, which then carry the main gate.
10. **Regions:** which regions are close to the person, or required.
11. **Reports:** the language and time zone of reports. Times are always recorded in UTC, with local time added if the person wants it.
12. **Apple services:** for Xcode Cloud, whether the person has the Apple Developer Program, admin rights on the repository and an App Store Connect API key for scripted starts.
13. **Preview services:** whether the person accepts Preview terms, which Google Device Run needs.
14. **Agent plan:** which agent client coordinates, the stop threshold of its plan, such as 97 % of the weekly limit, and the warning and closing marks below it, such as 90 % and 95 %. The coordinator reads the usage itself (see [the agent's usage limit](agent-usage-limits.md)).

Before planning, read the rules the person stated in earlier sessions, from wherever the agent client keeps lasting preferences.

If the person cannot answer the quota question, check the quotas yourself during setup with read-only commands (see each provider reference). Ask for quota increases early, before the first batch that needs them: they take from hours to days.

## Choose the machine for each check

Every check runs on a machine of its own platform: Windows code on Windows, Linux code on Linux, Apple code on a Mac. Do not use cross-compiled stand-ins, such as MinGW or clang-cl on Linux in place of MSVC on Windows. They hit toolchain gaps and are not the real build.

Cheapest first:

1. Free CI: for a public repository, GitHub-hosted Linux, Windows and macOS runners, where each line of work gates its branch with a full run started by hand (see [CI and caches](ci-and-cache.md#free-ci-as-the-main-gate)), plus Xcode Cloud's included hours;
2. The person's own machines, including spare machines and devices reached over SSH, with the daily machine's build lock kept for work only that machine can do (see [local machines](local-machines.md#the-daily-machine-must-never-freeze));
3. Spot Linux machines, for what CI does not run and for every Linux or Docker check that would otherwise wait for the local lock;
4. A prepared, deallocated Windows VM;
5. GPU machines;
6. A virtual Mac by the minute, such as a NoMac session, for short Apple-only work that needs no real GPU, no tvOS and no visionOS, with public code only (see [NoMac](nomac.md));
7. A bare-metal cloud Mac, the most expensive, planned as a rare day at the cheapest provider with stock (see [cloud Macs, cheapest first](budget-and-quotas.md#cloud-macs-cheapest-first)). It also serves as a second Mac when the local Mac's build lock queue grows with more Apple-only work than a few virtual Mac sessions carry.

Device labs (AWS Device Farm, Google Device Run) sit outside this order. Use them only for what real hardware alone shows, after simulators and emulators passed.

Apple work stays on the local Mac, in CI or in Xcode Cloud. Before renting, check the free and cheaper options in [budget and quotas](budget-and-quotas.md#cheaper-or-free-options-before-renting): CI minutes, Xcode Cloud hours, spare machines and Docker. For real-hardware checks, Google Device Run's Preview rates are lower than Device Farm's. A self-hosted runner on a public repository is the person's call, and takes only runs started by hand (see [self-hosted runners](self-hosted-runners.md#security-on-a-public-repository)).

When several lines of work start full CI runs at once, their jobs queue behind the runners' concurrency limit. Stagger the starts and count the queue in the plan. When the queue still holds gates back for hours, a machine the plan already rents, such as a cloud Mac with idle hours of its lease, can take the queued kind of job as a self-hosted runner (see [self-hosted runners](self-hosted-runners.md)).

## Size the machine from measured numbers

Measure, then plan. Record the duration of each kind of job in the tracker and use it for the next estimate. Typical durations for one large C++ project, as first guesses to replace with your own:

| Job | Machine | Duration |
| --- | --- | --- |
| Full cold test build | Windows laptop | About 56 min |
| Fresh tree with the remote cache for dependencies | Local Mac | About 21 to 25 min, instead of 38 without the cache |
| One commit with two compilers | Shared 32 vCPU Linux machine | About 30 to 35 min |
| A 7-commit branch with sanitizers and GPU tests | Linux GPU machine | About 3 to 4 hours |

Memory decides the parallelism, not the cores. Count the peak memory of compiles and links per job and keep about 15 % free (see [batches](batches.md)).

## The shutdown timer

Every machine gets a self-destruct timer set to the estimate plus a margin, such as +50 %. [Safety and cleanup](safety-and-cleanup.md#the-self-destruct-timer) has the commands, how to extend it, and the one case where a session stops early.

## Estimate every batch

Estimate before every launch:

```text
cost = price per hour × hours × machines + storage + public IPs + transfer + per-call charges
```

Example with prices to recheck on the day: a spot Linux machine seen at US$0.60 an hour, for 3 hours, with a prepared image whose 20 GB snapshot costs about US$0.05 per GB-month, gives about US$1.80 for compute plus about US$1 a month for the image.

Billing granularity changes the estimate for short runs. Check each provider's current terms:

| Provider | What was documented when checked |
| --- | --- |
| AWS Linux, on-demand and spot | Per second, with a 60-second minimum |
| AWS Windows | Per second, with a 60-second minimum |
| AWS Mac dedicated host | A 24-hour minimum allocation, then per second |
| Azure VMs | Billed while allocated. A deallocated VM bills only its disks and any public IP |
| Google Cloud VMs | Per second, with a 1-minute minimum |
| Scaleway Mac mini | Hourly, with a 24-hour minimum lease |

The provider references hold the details and the exact sources.

## Split the budget

Ask for the hard monthly limit and split it per provider. An example with a US$120 monthly limit:

| Share | Amount |
| --- | --- |
| The monthly cloud Mac day | About US$30 at AWS, or about €5.30 at Scaleway when it has stock |
| Azure: the Windows VM and its disk | About US$10 |
| Prepared image storage | About US$5 |
| Linux machines | The rest, about US$75 a month or about US$2.50 a day |

The daily allowance is the share left ÷ the days left in the month. A batch that would pass it waits for the next day or goes to the person with its estimate. Stop when the month's share runs out. [Budget and quotas](budget-and-quotas.md) has the spend checks and the alarms.

## Report to the person

Use plain words, in the person's language, with the cost of each action. Use the same status, cost and platform emojis as the [tracker's legend](../assets/cloud-tracker.md#-legend), so a report and the tracker read the same way.

- **Daily:** Each provider's billed spend this month with the date of its data, what it does not hold yet, the share left and the projected month end (see [report the spend](budget-and-quotas.md#report-the-spend)).
- **Per batch:** What ran, pass or fail of each job with the failing tests, the duration, the cost, the cache hit rate and the confirmation that everything was deleted.
- **Before any spend above the daily allowance:** The job, the machine, the estimated time and the estimated cost. Wait for an explicit go.
- **When something is impossible or blocked by a platform limit:** Stop and give the person simple options, each with its cost. Never change direction alone.

An example message before a launch:

```text
🟡 Next batch: 3 lines of work, 9 jobs, on one 🐧 Linux spot machine with 32 cores in us-east-1.
💰 Estimate: about 3 hours at about US$0.60 an hour, so about US$1.80. The machine shuts itself down after 4.5 hours.
🟡 This month so far: US$41.20 of the US$75 Linux share (55 %), so US$33.80 is left, US$2.25 a day.
🟢 The batch fits today's allowance, so I am starting it now.
```

And a report after the batch:

```text
🟠 Batch done in 2 h 50 min with one failing job, about US$1.70. Machine deleted and proven gone ✅.
🐧 Linux: ✅ physics (gcc, clang), ✅ nodes (gcc, clang), ❌ render (asan): 2 tests failed, log at results/render/asan-tests.log.
🤖 Android emulator: ✅ 43 tests. 📱 Device Farm phones: ✅ 41 tests, ⏭️ 2 skipped (rotation needs a person on a physical device).
Cache hit rate 87 %.
```

## Coordinate many lines of work

- One coordinator owns the plan, the batch line, the spend and the cloud credentials. Lines of work hand over bundles, never machines.
- Lines of work ask the coordinator before any extra spend. If a line of work says it was refused a permission and asks the coordinator to do the action instead, the coordinator refuses and tells the person.
- Never cancel a CI run that someone started by hand. Push CI may cancel runs that newer pushes replaced.
- Design decisions that come up in a batch go to the coordinator. It decides from how the leading tools do it, and asks the person only what is truly the person's call.
- Results go back to each line of work in its own words, with the paths of the failing logs.
- A report from a line, a watcher or a notification counts only with its log. The coordinator reads the failing logs before it decides anything (see [read the results](batches.md#read-the-results-and-send-them-back)).
- Each line attached to a shared machine gets a fixed share of its compile jobs, and the coordinator watches the load and opens another machine before a line starves (see [batches](batches.md#memory-decides-the-parallelism-not-the-cores)).

### What every brief tells a line of work

When the lines are agents, the brief is all they know, so it carries these rules:

- **Wait inside the turn.** An agent that ends its turn to "wait for a background notification" never wakes up, because the notification reaches only a live turn. A line waits with a bounded polling loop, such as a look at its run every few minutes up to a deadline, inside the same turn.
- **Hand back early with the exact state.** Before its context runs out, a line hands back its commits with their hashes, what passed with log paths, what still runs and where, and the next step, and writes the same into its state file.
- **Prepare its own devices.** Its check scripts boot their emulator or simulator by exact ID, wait for boot completion with a bound, run and shut it down (see [device testing](device-testing.md#how-tests-find-start-and-capture)).
- **Use its share.** It builds with the compile jobs and link pool the coordinator gave it on a shared machine.

The coordinator checks each line's state at its own schedule, and resumes any line that stopped in the middle of a wait, from its state file.

## Worked example

A person writes: "I build a C++ engine for Linux, Windows, macOS, iOS, Android and web. I have a MacBook Pro (12 cores, 36 GB) that is my daily machine, and a Windows laptop with 16 GB. I have AWS and Azure. The repository is public on GitHub. My limit is US$120 a month. Two agents work in parallel. Yes to the tracker."

The plan:

- **GitHub-hosted runners,** since the repository is public: each agent gates its branch with the full CI run started by hand, on Linux, Windows and macOS, at no cost.
- **Local Mac,** behind the lock, with the small compile job count the person chose: Apple builds, iOS and tvOS simulator tests, the Android emulator for quick checks. Syntax checks without the lock. Linux Docker runs leave the lock for the cloud Linux machine.
- **Windows laptop over SSH:** Each commit built alone, with the tests only at the head, since CI already runs the head's tests. Swapchain and OpenGL window tests skip there and go to the Azure VM.
- **AWS spot Linux** (32 vCPU, 64 GB, nested virtualization), once or twice a day: every commit alone, which is the level the person chose, a second compiler over each line, sanitizers, the Android emulator with the CI image, fuzzers. Prepared image, sccache with an R2 bucket. Load tests run on a small spot machine of their own.
- **Azure Windows GPU VM,** deallocated between batches: desktop-session GPU tests, about twice a week.
- **AWS Device Farm:** Four phones covering the Adreno, Mali and PowerVR GPU families, once per block of work, with a 30-minute job timeout.
- **Xcode Cloud:** A manual-start workflow with the iOS, iPadOS and tvOS simulator tests, started once per block of work when the local Mac is busy, inside the 25 included hours.
- **Cloud Mac:** Not needed this month, since the local Mac, Xcode Cloud and CI cover Apple work. If one is needed later, Scaleway comes first when its stock shows, with an AWS Mac host as the fallback.
- **Budget:** US$75 Linux, US$10 Azure, US$5 images, US$30 kept for a Mac day or Device Farm.
- **Tracker:** `CLOUD.md` next to the person's planning files, created from the template and updated right after every change of state (see [the tracker procedure](tracker.md)).

A boundary in the same case: the person also asks for Apple TV tests on real hardware. No researched cloud rents an Apple TV. The plan says so, keeps tvOS on simulators, and lists the one-time pairing step on the person's own Apple TV if they want hardware coverage.

A failure in the same case: the setup check shows 5 vCPUs of standard spot quota, below the 32 the plan needs, and 0 for the G family, on-demand and spot. File the requests at once, with the person's go. GPU batches wait until the G quota arrives, and the plan says so.

## Worked example: a long push

A person runs four lines of work at once for several weeks on a public repository, with a local Mac, a Windows laptop, AWS and a Scaleway account, under a hard monthly limit.

- **Free CI is the gate.** Each line of work pushes its branch and starts the full matrix by hand on it. The starts are staggered, since four full matrices at once queue behind the macOS limit of the free runners.
- **One shared development machine** holds a worktree for each of the four lines, with one compiler cache, so every line builds and tests Linux code in minutes through the runner script. Its timer is extended while the lines work, and it is deleted when they end (see [the development machine](development-machine.md)).
- **Paid Linux batches run only what CI does not.** The full matrix already runs the sanitizers and GPU tests of each line, so the person chose head-only batches and accepted that an intermediate commit that breaks alone shows only when someone checks it out. The batch runs a second compiler at each line's head and the load tests, the load tests on a small machine of their own. The coordinator gathers the ready bundles of every line into one machine, with a disk sized for all of them and the sum of their compile jobs within its vCPUs.
- **The local Mac's lock serves Apple-only work.** When its queue grows past what the day can clear, the coordinator rents a second Mac from the cheapest provider with stock, polls the stock until it shows, schedules its deletion at once, and moves the Apple-only work there for its 24 hours. While the hosted macOS queue holds the gates back, that Mac also registers as a self-hosted runner for the macOS jobs of runs started by hand, with the person's go, and both its runners and its routing variable go before its deletion.
- **The Windows laptop** builds MSVC and runs the Direct3D tests at no cost, each commit built alone with the tests at the head.
- **The monthly limit** is checked before every launch, and the tracker records every launch and deletion as it happens.

## Sources

Checked on 2026-12-02: the self-hosted runner pages in [self-hosted runners](self-hosted-runners.md#sources). Checked on 2026-11-30: [GitHub Actions limits](https://docs.github.com/en/actions/reference/limits) and the Scaleway terms in [Scaleway](scaleway.md#sources). Checked on 2026-11-26: [EC2 pricing](https://aws.amazon.com/ec2/pricing/), [Azure VM states and billing](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing), [Compute Engine VM pricing](https://cloud.google.com/compute/vm-instance-pricing), [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions), [secure use of GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use), [Xcode Cloud](https://developer.apple.com/xcode-cloud/) and the [Test Lab deprecation FAQ](https://firebase.google.com/docs/test-lab/migrate-faq). See [sources](sources.md) for the full record.
