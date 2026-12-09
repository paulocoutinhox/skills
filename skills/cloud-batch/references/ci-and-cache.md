# CI and the remote compiler cache

Read this when you set up the compiler cache for batch machines, CI and local worktrees, when you make CI faster and cheaper, or when CI can be the main gate. The sccache, Cloudflare R2 and CMake facts were checked on **2026-11-26**, and the GitHub concurrency limits on **2026-11-30** (see [sources](sources.md)).

## The remote compiler cache

Use sccache with an S3-compatible bucket, so batch machines, CI and local builds share compiled objects. A short session then spends its time testing instead of compiling dependencies. Cloudflare R2 suits this well because it charges no egress.

**R2 prices seen on 2026-11-26** (Standard class): US$0.015 per GB-month, US$4.50 per million Class A operations (writes), US$0.36 per million Class B operations (reads). The free tier covers 10 GB-month, 1 million Class A and 10 million Class B operations a month. Check the [R2 pricing page](https://developers.cloudflare.com/r2/pricing/) again before a plan.

**Lifecycle rules** on the bucket, created only with the person's go:

- Expire objects after 30 days (`Expiration` with `Days: 30`);
- Abort incomplete multipart uploads after 1 day (`AbortIncompleteMultipartUpload` with `DaysAfterInitiation: 1`). Every R2 bucket has a default rule of 7 days, and 1 day is tighter.

**Settings for sccache** inside the build's environment only:

| Variable | Value |
| --- | --- |
| `SCCACHE_BUCKET` | The bucket name |
| `SCCACHE_ENDPOINT` | `https://<account id>.r2.cloudflarestorage.com` |
| `SCCACHE_REGION` | The value `auto` for R2 |
| `SCCACHE_S3_KEY_PREFIX` | The prefix `sccache/`, so other cache layers can share the bucket under other prefixes |
| `SCCACHE_S3_USE_SSL` | `true` |
| `SCCACHE_IDLE_TIMEOUT` | The value `0`, so the server runs until it is stopped |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | The R2 token's key pair, mapped from the project's own variables |

In CMake, set `CMAKE_C_COMPILER_LAUNCHER=sccache` and `CMAKE_CXX_COMPILER_LAUNCHER=sccache`. The launcher works with the Makefile and Ninja generators only, not with the Xcode or Visual Studio generators, so use Ninja for cached builds.

**Remote machines get the cache credentials through stdin** of the SSH command, read with `IFS= read -r` and kept only in the job's environment. They are never written to disk:

```bash
printf '%s\n%s\n' "$PROJECT_R2_KEY_ID" "$PROJECT_R2_SECRET" | ssh -i ~/.ssh/<project>-batch-<session> -o IdentitiesOnly=yes -o UserKnownHostsFile=~/.ssh/<project>-batch-<session>.known_hosts -o StrictHostKeyChecking=accept-new -o BatchMode=yes batch@<host> 'IFS= read -r AWS_ACCESS_KEY_ID; IFS= read -r AWS_SECRET_ACCESS_KEY; export AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY; uv run ~/<run name>-run.py batch/results/<run name>'
```

The `printf` command is a shell builtin, so the secrets do not appear in the process list. In a Python orchestrator, pass them as the `input` of `subprocess.run`, never as arguments. The other sccache variables hold no secret, so `run.py` or the prepared image sets them.

### Share objects across folders

- Set `SCCACHE_BASEDIRS` (sccache 0.14.0 and later) to the tree root, or to every worktree root, separated by `:` (`;` on Windows). Paths must be absolute. Objects then hash without absolute paths, and different folders share them. The longest matching prefix wins.
- The server reads its base folders when it starts. So start one server per build with its own port (`SCCACHE_SERVER_PORT`), or stop the server before you change the variable.
- Put the clone at the same path as the CI runners, such as `/home/runner/work/<repo>/<repo>` for GitHub-hosted Linux runners, so CI and batch machines share objects even without base folders.
- Add path prefix maps to the compile flags (`-ffile-prefix-map=<tree root>=.`, which also covers `-fmacro-prefix-map`), so paths inside objects and debug info do not depend on the checkout folder.

### What goes in the bucket

- The bucket holds compiler objects, dependency sources, prebuilt third-party packages and tools. It never holds the project's own linked libraries or binaries, so every run links the project fresh from cached objects.
- Use keys that change with everything they depend on: compiler version, flags, dependency versions, the lock file.
- Report the hit rate after every batch: `sccache --show-stats` prints a `Cache hits rate` line. Run `sccache --zero-stats` before the build so the number covers that build alone.

## Free CI as the main gate

For a public repository, standard GitHub-hosted runners cost nothing, on Linux, Windows and macOS alike. So they carry the gate, and paid machines carry only what CI does not run:

- **Each line of work gates its own branch** with a full CI run started by hand, without a pull request: `gh workflow run <workflow> --ref <branch>`. The workflow needs a `workflow_dispatch` trigger. The line of work pushes its branch, starts the run and reads its result before it asks to land.
- **Paid batches keep only the rest:** The proof of each line at the level the person chose, a second compiler over a whole line, the sanitizers over a line, GPU tests, benchmarks and load tests. Never pay for a job that the free run already proves. When the full matrix runs the sanitizers, the GPU tests and the integration suites of each line, the person can choose batches that test only the head of each line (see [choose what the batch proves](batches.md#choose-what-the-batch-proves)).
- **Concurrency is limited.** The Free plan runs 20 jobs at once, with at most 5 on macOS, and Pro and Team raise only the total. When several lines start full matrices at once, their jobs queue. Stagger the starts, and count the queue time in the estimate of when a gate answers.
- **A job runs at most 6 hours.** Shard a suite that would pass it.
- **Every step has a `timeout-minutes`.** A job's default limit is 360 minutes, so a step that hangs, such as a tool that waits without a bound for a headless browser, holds a runner for 6 hours and the gate answers nothing. Give every step a limit a little above its measured time, and the job one above the sum (see [Linux GPU and browsers](linux-gpu-and-browsers.md#browsers)).
- **When the hosted queue is the bottleneck,** such as macOS jobs that wait for hours behind the macOS limit, a machine the project already rents can take those jobs of runs started by hand as a self-hosted runner (see [self-hosted runners](self-hosted-runners.md)).

For a private repository, the same runs bill per minute against the plan's included amount, so the order of [interview and plan](interview-and-plan.md#choose-the-machine-for-each-check) decides case by case.

## Keep CI fast and cheap

**Two levels:**

- Every push runs a small set that answers in about 10 to 15 minutes, such as format, lint and unit tests on two systems. Superseded push runs may cancel themselves.
- Every other job runs only when started by hand (`workflow_dispatch` on GitHub Actions): the full matrix, on a line of work's branch when its block of work is ready, with its failures fixed together. A run started by hand always finishes. Never cancel one.

**The full matrix:**

- Builds exactly what ships, every architecture the releases hold, and tests the common platforms;
- Has no job that repeats what another job proves;
- Gives every job and step a short fixed name.

**Build each artifact once per run.** Jobs hand built SDKs or binaries to each other as run artifacts with a short retention, such as 1 day. The slices of a multi-platform package build in parallel jobs, and one job joins them.

**Shard the longest suites,** such as sanitizers and long integration suites, so that together they run every test once, through a shard index and count, such as `--shard <i>/<n>`.

**The cache in CI:**

- Use the same bucket as the batch machines, with repository secrets of the same names as the local variables.
- Pull requests from forks get no secrets, so they build without the cache. That is expected.
- Every job that compiles ends with a step that prints the cache hit counts.
- A cache read that times out against the bucket before any test ran is a failure of infrastructure, not of the code. Once the whole run has ended, rerun only the failed jobs with `gh run rerun <run id> --failed`, and never count it as a test failure or rerun a job whose tests failed.

**Every cache in layers,** each under its own prefix in the bucket:

- Compiler objects;
- Dependency sources;
- Prebuilt dependency packages, such as OpenSSL;
- Gradle dependencies;
- Downloaded tools, such as a shader compiler, the Emscripten SDK and Gradle itself.

Each layer is an archive under a key that changes with everything it depends on. One job saves each layer, only on the default branch, and only when it succeeded with a key the bucket lacks. All other jobs only read. The bucket expires every object after 30 days.

**Smaller debug info:** CI's Debug trees keep only file and line information (`-g1`, or the project's equivalent), so cache objects stay small and links use less memory. Release builds keep full debug info for crash reports.

**Two repository habits to offer, which the person decides:** deleting the CI runs of deleted branches so the runs list stays readable, and letting no bot open pull requests, dependency updaters included, since a pull request stays in the history for good.

**A self-hosted runner on a public repository** takes only runs started by hand, and only with the person's go, since a pull request from a fork could run code on it. [Self-hosted runners](self-hosted-runners.md#security-on-a-public-repository) has the rules.

## Release downloads fail now and then

Downloads of GitHub release assets can fail for hours, such as with the undocumented status HTTP 618, from cloud machines and from GitHub-hosted runners alike, while the status page says that everything is operational. So:

- For a batch, the controller downloads each pinned tool once, checks its SHA-256 against the pin, and ships it next to the bundle. The job uses that file in place and downloads nothing.
- A job whose working folder is the bundle folder must not copy that archive onto itself. The `cp` command fails with "are the same file", and the step fails for no real reason. Compare the resolved paths first, and skip the copy when they match.
- In CI, the tools layer of the bucket serves the same purpose.
- A rerun is right only for a failed download of infrastructure, never for a failed test.

## A release rebuilt under the same version

Some tools keep one version and rebuild its release for each new commit, so a pin names a commit and the hashes of its assets under a version that does not change. Once the release is rebuilt, the old pin's hashes no longer match its assets:

- **Fresh machines cannot download the pinned binary.** The check of the SHA-256 fails, as it must. Never loosen it.
- **Land the new pin first.** The change that pins the new commit and its hashes lands on main before any batch that needs the tool, and lines rebase onto it (see [build first](batches.md#build-first-rent-second)).
- **Until it lands, build the pinned commit from source** on fresh batch machines, from the tool's source archive checked against its pinned hash. That is the tool the pin names, so the results still count.
- **Ship the tool with the bundle** when the controller still holds a checked copy of the pinned binary, as for any download that fails (see [release downloads fail now and then](#release-downloads-fail-now-and-then)).

## GitHub-hosted runners

Seen on 2026-11-26. Check the runner list and prices again before a plan.

| Runner | Labels | Hardware | Price per minute in private repositories |
| --- | --- | --- | --- |
| Standard macOS, Apple silicon | `macos-latest`, `macos-15`, `macos-26` | 3 CPU, 7 GB, 14 GB SSD | US$0.062 |
| Standard macOS, Intel | `macos-15-intel`, `macos-26-intel` | 4 CPU, 14 GB | US$0.062 |
| Larger macOS, Intel | `macos-26-large` | 12 CPU, 30 GB | US$0.077 |
| Larger macOS, Apple silicon | `macos-26-xlarge` | 5 CPU with GPU acceleration, 14 GB | US$0.102 |
| Standard Linux x64, 2 cores | `ubuntu-latest` | 2 CPU | US$0.006 |

- Standard runners are free for public repositories. Larger runners always bill.
- Each plan includes a monthly amount in dollars for private repositories, such as US$12 on Free and US$18 on Pro or Team.
- A job runs at most 6 hours.
- Concurrent jobs, seen on 2026-11-30: Free 20, Pro 40, Team 60 and Enterprise 500 in total, with at most 5 macOS jobs at once on Free, Pro and Team, and 50 on Enterprise. Jobs past the limit wait in a queue.
- Each macOS image carries one major Xcode version with several minor versions, listed in the [runner-images](https://github.com/actions/runner-images) README. Select the Xcode the project needs with `sudo xcode-select -s /Applications/Xcode_<version>.app`, and check that the version exists in the image.
- Nested virtualization does not work on Apple silicon macOS runners, so the Android emulator gets no hardware acceleration there. Run emulator tests on a Linux machine with KVM (see [Android emulator](android-emulator.md)).
- Hosted runners are virtual machines. Do not take GPU timings from them.
- A macOS image with a new Xcode label can fail to start jobs for a while, with "The job was not acquired by Runner of type hosted even after multiple attempts". It is a failure of infrastructure: once the run ends, rerun only the failed jobs with `gh run rerun <run id> --failed`.

**Start and watch the full matrix by hand:** `gh workflow run <workflow> --ref <branch>`, then `gh run watch <run id>` in the background, or `gh run view <run id> --json status,conclusion` every several minutes, not every few seconds.

## Sources

Checked on 2026-12-15: [workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), for the job default of 360 minutes and the step `timeout-minutes`. Checked on 2026-12-02: the self-hosted runner pages in [self-hosted runners](self-hosted-runners.md#sources). Checked on 2026-11-30: [GitHub Actions limits](https://docs.github.com/en/actions/reference/limits). Checked on 2026-11-26: [sccache S3](https://github.com/mozilla/sccache/blob/main/docs/S3.md), [sccache configuration](https://github.com/mozilla/sccache/blob/main/docs/Configuration.md), [sccache v0.14.0](https://github.com/mozilla/sccache/releases/tag/v0.14.0), [R2 pricing](https://developers.cloudflare.com/r2/pricing/), [R2 lifecycles](https://developers.cloudflare.com/r2/buckets/object-lifecycles/), [R2 S3 API](https://developers.cloudflare.com/r2/api/s3/api/), [CMAKE_LANG_COMPILER_LAUNCHER](https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_COMPILER_LAUNCHER.html), [GCC options for code generation](https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html), [workflow_dispatch](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows), [secure use of GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use) and [gh run](https://cli.github.com/manual/gh_run). See [sources](sources.md) for the full record.
