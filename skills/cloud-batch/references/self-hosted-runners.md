# Self-hosted runners: a rented machine that helps free CI

Read this when hosted CI jobs wait in a queue for hours, when a rented machine has paid time with no batch work, or when CI needs hardware that hosted runners lack. The macOS example is a Scaleway Mac mini M4 (macOS 27, Xcode 27.2 installed without sudo) registered to a public GitHub repository. With every fix below, a full macOS CI job passes end to end on such a runner: the job that builds the macOS SDK of a full matrix started by hand takes about 13.5 minutes, with the setup action skipped, Python from uv, the AWS CLI from `pkgutil` and zstd built from source. On Linux and Windows, check each step on the machine the first time, since their tools and services differ. GitHub's docs, the `actions/runner` release v2.338.2 and its source, and the `setup-python` docs were checked on **2026-12-02** (see [sources](sources.md#self-hosted-runners)).

## The strategy

A machine the project already pays for registers as a GitHub Actions self-hosted runner, and the jobs that wait longest on hosted runners run there instead. A typical case: the macOS jobs of full CI runs started by hand queue for hours behind the hosted macOS concurrency limit (5 jobs at once on the Free, Pro and Team plans), while a Mac rented for a 24-hour lease has idle hours. Two runner instances on that Mac pick up the macOS jobs within seconds of a run's start, instead of hours in the hosted queue.

It pays off when all of these hold:

- The machine is already rented, or would be rented anyway, such as a cloud Mac day, a large Linux batch machine with a warm compiler cache, or a Windows GPU VM;
- The jobs it takes are the slow or queued part of CI, not jobs that hosted runners finish quickly;
- The jobs need nothing the machine cannot give without weakening it, such as `sudo` on a machine where the batch user has none (see [choose the jobs](#1-choose-the-jobs)).

GitHub's billing docs list self-hosted runners as free usage, so only the machine costs money. The runner never changes the rule that a rented machine never sits idle: its CI jobs and the coordinator's batch backlog share it (see [share the machine with batches](#share-the-machine-with-batches)).

## Security on a public repository

GitHub's own advice is that self-hosted runners "should almost never be used for public repositories", because anyone can open a pull request, and a workflow from it can run code on the runner and stay on the machine. Using one on a public repository is therefore **the person's decision**, made with these rules, each with its reason:

- **Only runs started by hand reach the runner.** Route jobs to it only when `github.event_name == 'workflow_dispatch'`. Only people with write access can start such a run, while push and pull request runs stay on hosted runners (see [route the jobs](#9-route-the-jobs)).
- **Pull requests from outside need approval.** A pull request from a fork can change the workflow file itself and name the runner's label directly, and the routing variable cannot stop that. So the repository's approval policy for fork pull requests is `all_external_contributors` while a runner is registered (see [step 8](#8-require-approval-for-outside-pull-requests)), and a maintainer approves no fork run that targets the runner's label. GitHub's docs warn that approval lowers the risk but does not remove it.
- **Nothing on the machine is worth stealing.** No cloud keys, no personal sign-ins and no secrets beyond what the job itself receives. The machine is deleted after its lease, which ends any compromise with it.
- **One repository.** Register the runner at the repository level, so no other repository can schedule jobs on it.
- **Only machines the project rents itself.** A runner hands each job the repository's secrets, so never register one on a machine that a third party runs for you, such as a virtual Mac session rented by the minute (see [NoMac](nomac.md#a-third-partys-machine)).

## Set up a runner machine right the first time

Follow these steps in order. Steps 1 to 12 are written for a rented Mac, with `<owner>/<repo>` and the session values as placeholders. The [Linux](#linux-runners) and [Windows](#windows-runners) sections give the differences for those systems.

### 1. Choose the jobs

Route only jobs that need nothing the machine cannot give without weakening it. Keep a job on hosted runners when it needs:

- The `sudo` command, such as installing a system package or selecting another Xcode with `xcode-select`;
- A GUI login or the automation mode of macOS, such as Mac UI tests (see [Apple platforms](apple-platforms.md#ui-tests-for-macos-and-mac-catalyst));
- Simulators whose CoreSimulator needs `sudo xcodebuild -runFirstLaunch`. A rented Mac can have an older CoreSimulator than its Xcode, and then `xcodebuild` UI tests on simulators fail with "CoreSimulator is out of date".

### 2. List every command the jobs call, and check each on the machine

A hosted image carries hundreds of tools, and a rented machine does not. A job routed too early fails on the first tool the hosted image has and the machine lacks, one tool at a time, each costing a run. So before routing any job:

1. List the commands of every step of the jobs to route, and of every action they use, including the scripts of local actions: `grep` their `run:` blocks and the `.sh` and `.py` files they call. Cache scripts often call tools such as `aws` and `zstd` that no `run:` line shows.
2. Check each one on the machine with `command -v <tool>` over SSH, in the same `PATH` the runner gives its jobs (see [step 6](#6-give-the-jobs-their-path-and-tool-cache)).
3. Install every missing tool before the first job, as in [step 3](#3-install-the-missing-tools-without-sudo).

A Scaleway Mac has `jq`, `unzip`, `tar`, `curl` and `shasum`, and lacks `aws`, `zstd`, `xz`, `brew` and `xcodegen`. Install only what the routed jobs call and their own tooling does not download, such as `aws` and `zstd` when the project fetches `xcodegen` and `sccache` itself.

### 3. Install the missing tools without sudo

Put every tool in `~/.local/bin`, which the runner's `PATH` holds. Check every download against its published SHA-256 or signature before using it.

- **Python,** for jobs that need one, once: `uv python install 3.15 --default`. The uv tool puts `python`, `python3` and `python3.15` in `~/.local/bin`. Jobs skip the setup action on the runner, as [step 7](#7-keep-the-setup-actions-on-hosted-runners) shows.
- **AWS CLI.** The documented per-user install, `installer -pkg AWSCLIV2.pkg -target CurrentUserHomeDirectory -applyChoiceChangesXML choices.xml`, **fails over SSH** with "An error occurred establishing a connection to the installation service" (`PKInstallErrorDomain` code 201), since PackageKit needs a GUI session. Unpack the signed package instead:

  ```bash
  curl -fsSLO https://awscli.amazonaws.com/AWSCLIV2.pkg
  pkgutil --check-signature AWSCLIV2.pkg
  pkgutil --expand-full AWSCLIV2.pkg awscli-expanded
  cp -R awscli-expanded/aws-cli.pkg/Payload/aws-cli ~/aws-cli
  ln -sf ~/aws-cli/aws ~/.local/bin/aws
  ln -sf ~/aws-cli/aws_completer ~/.local/bin/aws_completer
  aws --version
  ```

  The command `pkgutil --check-signature` must report a package signed with an Apple-issued developer certificate and notarized before anything is copied. The command `aws --version` then answers with the version, such as `aws-cli/2.43.1`.
- **The zstd tool,** with no Homebrew and no sudo: download the release tarball of `facebook/zstd` and its `.sha256` file, check it, build only the program with the Xcode clang and copy it:

  ```bash
  curl -fsSLO https://github.com/facebook/zstd/releases/download/v<version>/zstd-<version>.tar.gz
  curl -fsSLO https://github.com/facebook/zstd/releases/download/v<version>/zstd-<version>.tar.gz.sha256
  shasum -a 256 -c zstd-<version>.tar.gz.sha256
  tar xzf zstd-<version>.tar.gz
  make -C zstd-<version>/programs zstd
  cp zstd-<version>/programs/zstd ~/.local/bin/zstd
  ```

  This builds v1.6.0 cleanly.
- **Xcode.** A workflow that selects Xcode with `DEVELOPER_DIR` set to `/Applications/Xcode_<version>.app/Contents/Developer`, the path of GitHub's macOS images, needs no `sudo xcode-select`, so install the needed Xcode without sudo at that path, such as `/Applications/Xcode_27.2.app`.

### 4. Download the runner and check it

Take the version and the SHA-256 from the release notes of `actions/runner`, then make one folder per runner instance. A runner runs one job at a time, so a 10-core, 32 GB Mac runs two instances, `-a` and `-b`. Two instances take the 10 macOS jobs of a full matrix one per instance at a time, so the macOS jobs of two runs started together queue behind each other. Count that queue when several lines of work start runs, and add instances only while the compile and link sums still fit. Size the count like bundles on one machine: the compile jobs of all instances together stay within the cores, and their link peaks within memory (see [batches](batches.md#memory-decides-the-parallelism-not-the-cores)).

```bash
curl -O -L https://github.com/actions/runner/releases/download/v<version>/actions-runner-osx-arm64-<version>.tar.gz
echo "<sha256 from the release notes>  actions-runner-osx-arm64-<version>.tar.gz" | shasum -a 256 -c
mkdir ~/actions-runner-a ~/actions-runner-b
tar xzf actions-runner-osx-arm64-<version>.tar.gz -C ~/actions-runner-a
tar xzf actions-runner-osx-arm64-<version>.tar.gz -C ~/actions-runner-b
```

### 5. Register each instance with a token from the controller

Get the token on the controller and pass it to the machine through stdin of the SSH command, never printed, written to a file or logged. It expires after one hour, and one token registers several runners. Export the full `PATH`, with `~/.local/bin` first, before `config.sh`, since it writes that `PATH` into the runner's `.path` file:

```bash
gh api -X POST repos/<owner>/<repo>/actions/runners/registration-token -q .token | ssh -i ~/.ssh/<project>-batch-<session> -o IdentitiesOnly=yes -o UserKnownHostsFile=~/.ssh/<project>-batch-<session>.known_hosts -o StrictHostKeyChecking=accept-new -o BatchMode=yes <user>@<host> 'IFS= read -r T; export PATH="$HOME/.local/bin:$PATH"; cd ~/actions-runner-a && ./config.sh --url https://github.com/<owner>/<repo> --token "$T" --name <project>-batch-<session>-a --labels <project>-mac --unattended --replace --work _work'
```

The command `config.sh --unattended` takes the token only as an argument, so it shows in the machine's process list while `config.sh` runs. Accept that only when the token only registers runners, expires within the hour, and the rented machine has no other users.

### 6. Give the jobs their PATH and tool cache

Every job starts with the runner's `.path` file as its `PATH` and its `.env` file as extra variables. The script `config.sh` writes both (its `env.sh` does this). Check them before the first job:

- The file `.path` holds `~/.local/bin` as an absolute path, first.
- The file `.env` points the tool cache of the setup actions at a folder the runner user owns, since their default, `/Users/runner/hostedtoolcache` on macOS, needs sudo to create, and without it a setup action fails with `mkdir: /Users/runner: Permission denied`:

  ```text
  AGENT_TOOLSDIRECTORY=/Users/<user>/hostedtoolcache
  RUNNER_TOOL_CACHE=/Users/<user>/hostedtoolcache
  ```

- When several runners share one user, the `.env` of each one names its own port for the server of a compiler cache, such as `SCCACHE_SERVER_PORT=4226` for the first runner and `4227` for the second. A job that ends stops every process it started, and on a shared port that includes the server of sccache that the job of the other runner still compiles through, which then fails with "Connection reset by peer" and "The server looks like it shut down unexpectedly".

The runner reads both files only when it starts, so every change needs the [restart of step 11](#11-restart-after-every-change).

### 7. Keep the setup actions on hosted runners

The tool cache variables fixed the folder, not the install: the macOS installer of `actions/setup-python` runs `sudo installer -pkg`, and its macOS builds only work from `/Users/runner/hostedtoolcache`, by its docs. So the setup step runs only on hosted runners, and the runner uses the Python of [step 3](#3-install-the-missing-tools-without-sudo):

```yaml
      - uses: actions/setup-python@v7
        if: runner.environment == 'github-hosted'
        with:
          python-version: "3.15"
```

The `runner.environment` value is `github-hosted` or `self-hosted`, by GitHub's context reference. With this guard and `uv python install 3.15 --default` on the Mac, the macOS jobs run their Python steps. Apply the same check to every other setup action the jobs use.

### 8. Require approval for outside pull requests

With the person's go, read the repository's policy and set the strictest one while a runner is registered:

```bash
gh api repos/<owner>/<repo>/actions/permissions/fork-pr-contributor-approval -q .approval_policy
gh api -X PUT repos/<owner>/<repo>/actions/permissions/fork-pr-contributor-approval -f approval_policy=all_external_contributors
gh api repos/<owner>/<repo>/actions/permissions/fork-pr-contributor-approval -q .approval_policy
```

The default is usually `first_time_contributors`, and after the change it reads `all_external_contributors`. Record the earlier value for the teardown. In plain words for the person: this locks nothing for the project's own work. Pushes and runs started by hand by the project's people run as before. Only a pull request from someone who is not a member or owner of the repository and not a member of its organization waits until a maintainer approves its workflows.

### 9. Route the jobs

The workflow names the runner's label through a repository variable, so it never depends on a machine that will be deleted. Without the variable, the jobs run on hosted runners. The `runs-on` key may use the `vars` context, by GitHub's context table.

For a job that runs only in runs started by hand:

```yaml
jobs:
  apple-build:
    if: github.event_name == 'workflow_dispatch'
    runs-on: ${{ vars.PROJECT_MAC_RUNNER || 'macos-latest' }}
```

For a matrix job that also runs on push, only the macOS entry of a run started by hand goes to the runner:

```yaml
    runs-on: ${{ matrix.system == 'macOS' && (github.event_name == 'workflow_dispatch' && vars.PROJECT_MAC_RUNNER || 'macos-latest') || fromJSON('{"Linux":"ubuntu-latest","Windows":"windows-latest"}')[matrix.system] }}
```

Replace `PROJECT_MAC_RUNNER` with the project's own variable name and `macos-latest` with the hosted label the project uses. Turn the routing on and off with `gh variable set PROJECT_MAC_RUNNER --body <project>-mac` and `gh variable delete PROJECT_MAC_RUNNER`.

**Audit every job's `runs-on`.** The variable moves only the jobs whose `runs-on` reads it. A job that names a hosted label directly, such as `macos-26`, still queues on hosted runners while the runner sits idle. Before the first run, list every `runs-on` of every workflow file, such as with `grep -rn "runs-on" .github/workflows`, and give each job that should reach the runner the expression above.

What decides where a job lands and which workflow it runs:

- **A run reads the workflow of its own commit.** The routing change, and each workflow fix such as the guard of step 7, reach only branches that contain that change. The command `gh run rerun --failed` reruns with the workflow of the run's own commit, so a rerun of an old branch fails the same way. Rebase old branches onto the commit with the fixes, then start a new run.
- **A run takes `runs-on` when it is queued.** Runs queued before the variable existed keep the hosted label they were queued with, and new runs take the variable.
- **A job whose label has no online runner waits.** It stays queued until a matching runner comes online, and fails after 24 hours in the queue.

### 10. Start each listener without sudo

```bash
cd ~/actions-runner-a && nohup ./run.sh > run.log 2>&1 < /dev/null & disown
```

The command `svc.sh install` on macOS installs a LaunchAgent in `~/Library/LaunchAgents` (its source shows this), which belongs to the user's login session, and a rented Mac reached over SSH has no GUI login. The known limit of `nohup`: a reboot stops the runners, so start them again after any reboot. Check that every runner shows `online` with `gh api repos/<owner>/<repo>/actions/runners`, then set the routing variable.

On a Mac with a GUI login, such as a Scaleway Mac after its first login through remote desktop (see [Scaleway](scaleway.md#simulators-and-a-gui-login)), `./svc.sh install` and `./svc.sh start` in each runner folder run the listeners as LaunchAgents of that session, which start again after a reboot that logs the user in.

### 11. Restart after every change

The runner reads `.env` and `.path` only at start, and a new tool on another path reaches jobs only through `.path`. After a change:

1. Wait until no job runs: `pgrep -f Runner.Worker` prints nothing. A listener (`Runner.Listener`) always runs, and a worker exists only during a job.
2. Stop the listeners of the changed folders. Stop only their own processes, walking each process tree from its `run.sh` as [batches](batches.md#attach-more-work-to-a-running-machine) shows, never by a broad name.
3. Start `./run.sh` again as in step 10, and check that the runners are `online`.

### 12. Run one job as a trial, then route the rest

Start one run by hand on a branch that holds every workflow fix, read its logs to the end, and route the other jobs only after it passes. Every failure of the trial is a missing tool, a missing path or a step that needs what the machine cannot give, so fix it with the steps above, or move the job back to hosted runners.

## Drain one runner for checks by hand

To use the Mac for checks that need it alone, such as UI suites on simulators or a GPU check, take one runner out and keep the others working:

1. **Wait for its job to end:** the runner shows `busy: false` in `gh api repos/<owner>/<repo>/actions/runners`, and no `Runner.Worker` runs under its folder.
2. **Stop its listener.** For a LaunchAgent, `launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/<the runner's plist>`, with the `actions.runner.*.plist` that `svc.sh install` wrote. For a `nohup` listener, stop its process tree as in [step 11](#11-restart-after-every-change). The runner then shows `offline`, and new jobs go to the other instances.
3. **Run the checks.**
4. **Bring it back:** `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/<the runner's plist>`, or `./run.sh` under `nohup` as in step 10, and check that it shows `online`.

## Share the machine with batches

The coordinator's own batch jobs and the CI jobs share the rented machine, and CI jobs keep it while they run:

- Before a batch job starts, check that no CI job is running: `pgrep -f Runner.Worker` prints nothing.
- When a CI job is running, the batch job waits, or runs with fewer compile jobs so the sums of [several bundles on one machine](batches.md#memory-decides-the-parallelism-not-the-cores) still fit.
- Count the runner instances as jobs of the machine when planning its backlog, so a cloud Mac's 24 hours stay full.
- Copy files with `scp` or `rsync` using `"${HOST}:path"`, with braces. In zsh, `"$HOST:h..."` reads `:h` as a history modifier of the variable and drops the host, so `scp "m1@$IP:home-folder/..."` loses its host and becomes a local copy.

## Teardown before the machine goes

Remove the runners before deleting the machine, so no run waits for a machine that is gone. On a machine with a lease, plan the teardown an hour before the lease ends, since queued jobs must drain first and a cloud Mac's deletion takes time of its own. In this order:

1. **Delete the routing variable first,** so new runs go to hosted runners: `gh variable delete PROJECT_MAC_RUNNER`.
2. **Let the queued jobs drain.** A job already queued for the runner's label keeps that label and would wait up to 24 hours, then fail. List the jobs of queued and running runs and check their `labels`, such as `gh api "repos/<owner>/<repo>/actions/runs/<run id>/jobs?per_page=100" -q '.jobs[] | select(.labels | index("<project>-mac")) | .name + " " + .status'`, and wait until none is left that has not started.
3. **Remove each runner** once it is not busy, with a remove token that goes through stdin and is never printed. The token expires after one hour:

   ```bash
   gh api -X POST repos/<owner>/<repo>/actions/runners/remove-token -q .token | ssh <the session's SSH options> <user>@<host> 'IFS= read -r T; cd ~/actions-runner-a && ./config.sh remove --token "$T"'
   ```

   This also clears the runner's local settings. A runner whose machine no longer answers is deleted through the API instead: `gh api -X DELETE repos/<owner>/<repo>/actions/runners/<runner id>`.
4. **Stop the listeners:** `launchctl bootout` for each LaunchAgent, as in [drain one runner](#drain-one-runner-for-checks-by-hand), or the process trees of the `nohup` listeners.
5. **Decide the approval policy with the person.** `all_external_contributors` can stay, since it costs the project's own work nothing, or go back to the earlier value read in step 8.
6. **Prove it:** the runner listing shows no runner of the session, and `gh variable list` lacks the variable.
7. **Delete the machine** as its provider reference says, prove it with the provider's listing, and update the tracker.

## Linux runners

The same steps, with these differences from GitHub's docs, the `actions/runner` release notes and the AWS CLI docs:

- **Commands and tools (steps 2 and 3).** List and check them the same way. The AWS CLI installs for one user without sudo by its docs: `./aws/install -i ~/aws-cli -b ~/.local/bin` from the unzipped package. Python comes from `uv python install <version> --default` as on macOS.
- **Runner (steps 4 and 5).** Download `actions-runner-linux-x64-<version>.tar.gz` (or `linux-arm64`), compare `sha256sum actions-runner-linux-x64-<version>.tar.gz` with the release notes, extract it into its own folder and run `./config.sh` with the same arguments.
- **Tool cache (steps 6 and 7).** The `setup-python` docs set `AGENT_TOOLSDIRECTORY` in the runner's `.env`, and its Linux installer needs no sudo, so the setup action can run there once the folder is writable.
- **Service (step 10).** Run `sudo ./svc.sh install`, then `sudo ./svc.sh start`, `status`, `stop` and `uninstall`. The command `./svc.sh install <user>` runs the service as another user. On Ubuntu and Debian, `needrestart` can restart the runner service in the middle of a job. The docs stop it with `echo '$nrconf{override_rc}{qr(^actions\.runner\..+\.service$)} = 0;' | sudo tee /etc/needrestart/conf.d/actions_runner_services.conf`.
- **Container actions and service containers** need a Linux runner with Docker.
- **One job per registration.** The command `config.sh --ephemeral` makes the runner take one job, after which GitHub removes its registration. GitHub recommends ephemeral runners for autoscaling and warns that reused hardware can leak data between jobs, so a machine that runs one job and is then deleted fits them best. The request `POST /repos/<owner>/<repo>/actions/runners/generate-jitconfig` makes a just-in-time runner of the same kind without a registration token.
- **When it is worth it:** A large Linux batch machine with a warm compiler cache whose batch is done but whose timer has time left, or a GPU machine for GPU tests that hosted runners cannot run. Its timer still terminates it (see [safety and cleanup](safety-and-cleanup.md#the-self-destruct-timer)), so the teardown runs before the timer ends.

## Windows runners

The same steps, with these differences from GitHub's docs, the release notes and the `setup-python` docs:

- **Commands and tools (steps 2 and 3).** List and check them with `Get-Command <tool>` in the runner's account.
- **Runner (steps 4 and 5).** Install in `C:\actions-runner`, which the release notes recommend for service permissions and long paths: download `actions-runner-win-x64-<version>.zip`, compare `(Get-FileHash -Algorithm SHA256 actions-runner-win-x64-<version>.zip).Hash` with the release notes, extract it, and run `.\config.cmd --unattended --url https://github.com/<owner>/<repo> --token <token> --labels <label> --runasservice` from a PowerShell with administrator rights.
- **Tool cache (steps 6 and 7).** The setup actions need administrator rights and 7-Zip on the `PATH`, and `AGENT_TOOLSDIRECTORY` moves their tool cache.
- **Service (step 10).** The service is chosen only during configuration. Manage it with `Get-Service "actions.runner.*"`, `Start-Service`, `Stop-Service` and, after a stop, `Remove-Service`. The options `--windowslogonaccount` and `--windowslogonpassword` set its account.
- **A service runs outside the signed-in desktop session.** Microsoft's docs say that every service runs in session 0 and cannot interact with the user since Windows Vista, so a runner service cannot run the OpenGL, windowed swapchain and UI tests that need the desktop (see [Windows desktop tests](windows-desktop.md)). Those need the runner started with `run.cmd` inside the signed-in session. Run one trial job that way before routing desktop tests to it.
- **When it is worth it:** The prepared Windows GPU VM, for GPU tests in CI. While it is deallocated, its runner is offline, and jobs for its label wait up to 24 hours, so delete the routing variable before deallocating it.

## Common mistakes

These apply to a rented Mac.

| Mistake | Fix |
| --- | --- |
| A setup action failed with `mkdir: /Users/runner: Permission denied` | Point `AGENT_TOOLSDIRECTORY` and `RUNNER_TOOL_CACHE` at a folder of the runner user in `.env` ([step 6](#6-give-the-jobs-their-path-and-tool-cache)) |
| The `setup-python` action then needed `sudo installer -pkg` | Run it only on hosted runners and install Python once with `uv python install 3.15 --default` ([step 7](#7-keep-the-setup-actions-on-hosted-runners)) |
| The cache scripts failed with `aws: command not found`, and `zstd` was missing too | List every command of the jobs and their actions before routing, and install what is missing ([steps 2 and 3](#2-list-every-command-the-jobs-call-and-check-each-on-the-machine)) |
| The per-user AWS CLI install failed over SSH with `PKInstallErrorDomain` code 201 | Check the package with `pkgutil --check-signature` and unpack it with `pkgutil --expand-full` ([step 3](#3-install-the-missing-tools-without-sudo)) |
| A compile failed with "Connection reset by peer" and "The server looks like it shut down unexpectedly" while the other runner of the same user finished a job | Give each runner its own `SCCACHE_SERVER_PORT` in `.env` ([step 6](#6-give-the-jobs-their-path-and-tool-cache)) |
| A change to `.env` or `.path` did not reach the jobs | Restart the idle listeners ([step 11](#11-restart-after-every-change)) |
| UI tests on simulators failed with "CoreSimulator is out of date" | Keep them on hosted runners, since the fix needs `sudo xcodebuild -runFirstLaunch` ([step 1](#1-choose-the-jobs)) |
| A branch made before a workflow fix kept failing, and `gh run rerun --failed` failed the same way | Rebase the branch onto the fix and start a new run ([step 9](#9-route-the-jobs)) |
| Runs queued before the variable existed never moved to the runner | They keep the label they were queued with. Start a new run |
| The command `scp "m1@$IP:path"` in zsh dropped the host | Write `"${IP}:path"` with braces ([share the machine](#share-the-machine-with-batches)) |
| The fork approval policy let earlier contributors run fork workflows without approval | Set `all_external_contributors` with the person's go ([step 8](#8-require-approval-for-outside-pull-requests)) |
| Some jobs still queued on hosted runners after the routing variable was set | Those jobs name a hosted label in `runs-on`. Audit every job ([step 9](#9-route-the-jobs)) |
| Hosted macOS jobs of a new Xcode label failed with "The job was not acquired by Runner of type hosted even after multiple attempts" | A failure of infrastructure. Rerun only the failed jobs once the run ends ([CI and caches](ci-and-cache.md#github-hosted-runners)) |
| Manual checks on the Mac fought CI jobs for its cores | Drain one runner first ([drain one runner](#drain-one-runner-for-checks-by-hand)) |
| The lease ended before the runners were removed | Plan the teardown an hour before the end ([teardown](#teardown-before-the-machine-goes)) |

## Sources

Checked on 2026-12-15: the remove token of the [self-hosted runner REST API](https://docs.github.com/en/rest/actions/self-hosted-runners), which `./config.sh remove --token` takes and which expires after one hour. Checked on 2026-12-02: [secure use of GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use), [add self-hosted runners](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners), [configure the runner application as a service](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/configure-the-application), [apply labels](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/apply-labels), [self-hosted runners reference](https://docs.github.com/en/actions/reference/runners/self-hosted-runners), [self-hosted runner REST API](https://docs.github.com/en/rest/actions/self-hosted-runners), [Actions permissions REST API](https://docs.github.com/en/rest/actions/permissions), [repository Actions settings](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository), [contexts](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts), [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions), the [actions/runner v2.338.2 release](https://github.com/actions/runner/releases/tag/v2.338.2) with its `config` usage text, `env.sh` and macOS `svc.sh` template, [Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash), [sha256sum](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html), [interactive services](https://learn.microsoft.com/en-us/windows/win32/services/interactive-services), the [AWS CLI install guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), the `pkgutil` man page of macOS 27, the [uv Python install reference](https://docs.astral.sh/uv/reference/cli/#uv-python-install), the [zstd releases](https://github.com/facebook/zstd/releases), the [zsh modifiers](https://zsh.sourceforge.io/Doc/Release/Expansion.html#Modifiers), the [setup-python advanced usage](https://github.com/actions/setup-python/blob/main/docs/advanced-usage.md#using-setup-python-with-a-self-hosted-runner) and the installers of [actions/python-versions](https://github.com/actions/python-versions/tree/main/installers). See [sources](sources.md#self-hosted-runners) for the full record and the open limits.
