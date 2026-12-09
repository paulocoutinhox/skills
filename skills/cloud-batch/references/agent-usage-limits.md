# The agent's usage limit

Read this when an AI coding agent coordinates batches, at the start of each session, and whenever the usage check crosses a mark. The agent's plan has a usage limit, like the cloud has a budget. The coordinator watches it the same way, because a session that runs out of plan stops in the middle of a turn, with no chance to clean up.

## Why it matters

A session once ran out of plan while cloud machines were still running. Nobody watched them, and the person had to shut them down by hand without knowing what each one was doing. Every rule below exists so that this never happens again.

## The marks

The person sets a stop threshold for their agent plan, such as 97 % of the weekly limit. At that point they switch to another account or plan and resume from the handoff file. The coordinator places three marks below the threshold and writes all of them in the plan:

| Mark | Example | What the coordinator does |
| --- | --- | --- |
| Warning | 90 % | Tells the person the percentage and when it resets. Keeps working |
| Closing | 95 % | Launches nothing new and follows [the closing steps](#closing-steps) |
| Stop | 97 % | Has already stopped. The person switches the account and a new session resumes |

The marks come from the person. The examples above are only defaults to suggest. The coordinator reads the usage itself, on a schedule, such as every 30 minutes, and also before every launch and every attach. It never waits for the person to report the usage.

Do not start work that cannot end, or be safely left to its timer, before the closing mark. A batch estimated at 3 hours with the usage at 93 % and rising fast is launched only if its machine's timer ends it with no agent watching.

## Closing steps

At the closing mark, in this order:

1. **Handoff first.** The handoff file is current all the time, not only at the end. Bring it up to date now: running machines, their timers, pending batches, the spend, the lines of work and the next step. Record the time the usage resets.
2. **Delete every hourly-billed machine and prove it,** with the deletion and the tag listing from [safety and cleanup](safety-and-cleanup.md#delete-everything-and-prove-it). Results that are not synced yet are synced first.
3. **Leases may stay, with a written end.** A machine billed by the day or with a minimum lease, such as a cloud Mac with a 24-hour minimum, may stay for the next account to reuse. It stays only when the handoff names its deletion step and the deadline for it, and when its own scheduled deletion is set where the provider offers one, as Scaleway does (see [the self-destruct timer](safety-and-cleanup.md#the-self-destruct-timer)).
4. **Check every timer.** Every machine that is left has a timer that terminates it. This is true from launch, not only at closing, so a sudden stop in the middle of a turn never leaves anything running unwatched.
5. **Update the tracker,** if one is kept, so it matches the real state.
6. **Tell the person right before stopping:** the usage, what was deleted with its proof, what still runs with its end time, and where the handoff file is. They can then check before they switch the account.

## Commands that read the usage

Each agent client shows its plan usage with its own command. This table keeps only a command that the client's official docs, or its own output, show to report the plan's usage or quota. Checked on 2026-12-01.

| Agent | Command | Runs from a script | What it shows |
| --- | --- | --- | --- |
| Claude Code | The command `claude -p "/usage"` in the terminal, `/usage` in a session | Yes, with `claude -p` | The plan's usage bars, such as the weekly percentage and when it resets |
| Google Antigravity | The `/usage` command in a session | No | "Current model credit consumption and quota limits" |
| Kimi Code | The `/usage` command in a session | No | Quota usage with progress bars and the percentage left. It works only with the Kimi Code platform |
| Gemini CLI | The `/stats model` command in a session | No | Token counts and quota information. The docs say Antigravity replaced it for unpaid and Google One users |
| Kiro CLI | The `/usage` command in a session | No | Usage statistics and the credits left |

Only the Claude Code command runs from a script without a person. For the others, the docs give no terminal command that prints the usage and exits, so the agent reads it with the session command, or the person does, at the same marks and on the same schedule. Kiro's docs say `/usage` prints the full breakdown in non-interactive runs, but they show no exact command line for it, so this skill gives none. Other clients are left out because their docs show no readout of the plan's limit (see [sources](sources.md#agent-usage-limits)).

**Claude Code.** `timeout 60 claude -p "/usage"`, run from a scratch folder, prints a line like `Current week (all models): 52% used · resets <date>`, a line for each model with its own limit, and hints of what uses the most. It sends no request to the model, so the check itself costs no usage. The scratch folder keeps the check away from the project's settings, hooks and files. When the usage service is busy, the output can show the last known values with a note that says how old they are, so the check treats that note as an old reading.

## Where the numbers come from

Each command reads the usage of the account it is signed in to, so the check must run with the same sign-in as the session it watches. Only what the official docs describe is listed here. An internal endpoint that a client calls is left out.

| Agent | Credential the command uses | Where it lives |
| --- | --- | --- |
| Claude Code | The claude.ai sign-in of `/login` or `claude auth login`. A script without a browser can use the `CLAUDE_CODE_OAUTH_TOKEN` variable that the person sets up | The macOS Keychain, or `~/.claude/.credentials.json` on Linux and Windows. With `CLAUDE_CONFIG_DIR` set, each folder holds its own sign-in, so a check for a second account sets the same folder |
| Google Antigravity | Not described for the terminal client | Not described |
| Kimi Code | The API key that `/login` asks for | `~/.kimi/config.toml` |
| Gemini CLI | Sign in with Google, or a key in `GEMINI_API_KEY`, or Vertex AI credentials | Google sign-in is cached on the machine. The docs do not say where |
| Kiro CLI | The sign-in of `kiro-cli login` first, then a key in `KIRO_API_KEY`. The command `kiro-cli whoami` shows which one is active | The docs do not say where the sign-in is kept |

Claude Code's docs mention a usage endpoint behind `/usage` but do not document it, so it is not used here. For a Claude Console organization billed by the API, the documented way to read usage and cost is the Usage and Cost Analytics API, or the older Usage and Cost API (`GET /v1/organizations/usage_report/messages` and `GET /v1/organizations/cost_report`), with an Admin API key kept in an environment variable such as `ANTHROPIC_ADMIN_KEY`. Those report API tokens and cost, not the limits of a Claude plan, and an individual Console account or a Team plan cannot create an Admin API key. Claude Enterprise uses an Analytics API key instead.

Never print, copy or store a token or a key to make a check work. The check uses the credential where the client already keeps it, and a missing or expired sign-in is a failed check, which the person fixes.

## A script for the check

An example check in Python with uv. It runs the command from a scratch folder with a time limit, reads the weekly percentage and prints which mark it crossed. It exits non-zero when it cannot read the usage, so a failed read is never taken as a low one:

```python
# /// script
# requires-python = ">=3.11"
# ///

import re
import subprocess
import sys
import tempfile

WEEK_LINE = re.compile(r"Current week \(all models\): (\d+)% used")


def read_usage() -> int:
    with tempfile.TemporaryDirectory() as scratch:
        result = subprocess.run(["claude", "-p", "/usage"], cwd=scratch, capture_output=True, text=True, timeout=60)

    match = WEEK_LINE.search(result.stdout)

    if result.returncode != 0 or match is None:
        raise RuntimeError(f"Could not read the usage: exit {result.returncode}, output: {result.stdout.strip()[:200]}")

    if "last-known usage" in result.stdout:
        print("Note: this is the last known usage, not a fresh reading.")

    return int(match.group(1))


def main() -> int:
    warning, closing, stop = (int(value) for value in sys.argv[1:4])

    try:
        used = read_usage()
    except (OSError, RuntimeError, subprocess.TimeoutExpired) as error:
        print(f"Usage check failed: {error}")
        return 2

    if used >= stop:
        print(f"Usage {used} %: at or past the stop threshold. Stop now.")
    elif used >= closing:
        print(f"Usage {used} %: closing mark reached. Follow the closing steps.")
    elif used >= warning:
        print(f"Usage {used} %: warning mark reached. Tell the person.")
    else:
        print(f"Usage {used} %: below every mark.")

    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Run it as `uv run check-usage.py 90 95 97`. The time limit lives in the script, so it works the same on macOS, Linux and Windows controllers. The script is for Claude Code, the only client in the table with a proven terminal command.

## Run the check on a schedule

Use the agent client's own session scheduler where it has one. In Claude Code, that is the session's scheduled tasks, such as `/loop 30m run the usage check and act on its mark`. Two facts shape how to use it:

- **Scheduled tasks die with the session.** They fire only while the session runs and is idle, and they stop when it exits or runs out of plan. That is exactly why every machine still needs its own timer: the check cannot act after the session is gone.
- **Each fire is a turn,** which sends the whole conversation and uses some of the plan. Keep the interval near 30 minutes. A shorter interval spends usage on watching.
- **Stop watchers that have nothing to watch.** Watchers of batches or CI runs that wake up only to report that nothing changed spend the plan's usage. Keep a watcher only while its machine or run has queued work, and stop it the moment the work ends. A batch controller started as a background task that notifies when it exits needs no watcher at all.

Where the client has no scheduler, read the usage at every substantial step, and always before a launch or an attach.

## Sources

Checked on 2026-12-01: the Claude Code pages on [costs and `/usage`](https://code.claude.com/docs/en/costs), [authentication](https://code.claude.com/docs/en/authentication) and [scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks), the Claude platform's [Usage and Cost API](https://platform.claude.com/docs/en/manage-claude/usage-cost-api), the Antigravity [getting started page](https://antigravity.google/docs/getting-started?tab=cli), the Kimi Code [slash commands](https://moonshotai.github.io/kimi-cli/en/reference/slash-commands.html) and [providers](https://moonshotai.github.io/kimi-cli/en/configuration/providers.html), the Gemini CLI [commands](https://geminicli.com/docs/reference/commands/), [authentication](https://geminicli.com/docs/get-started/authentication/) and [reference](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/cli-reference.md), and the Kiro [slash commands](https://kiro.dev/docs/reference/slash-commands/) and [authentication](https://kiro.dev/docs/getting-started/authentication/). The Claude Code output was read from a real run on the same day. See [sources](sources.md#agent-usage-limits) for the full record and the open limits.
