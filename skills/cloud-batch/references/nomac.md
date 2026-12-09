# NoMac: virtual Macs by the minute

Read this when Apple work is short and needs no real GPU, such as a compile check, an Apple-only compile fix or iOS simulator tests, and the local Mac's lock is busy. NoMac rents a virtual Mac session through an HTTP API, billed by the minute, so it fills the gap between the local Mac and a bare-metal cloud Mac day. The API, prices and limits were checked on **2026-12-15** against NoMac's docs (see [sources](sources.md#nomac)).

The general rules of this skill apply unchanged: batches, fresh trees, honest exit status, a limit that ends the machine, proven cleanup and a tracker row for every change of state.

## What a session is

- **A virtual Mac on Apple silicon.** Each session is a fresh virtual machine, and stopping it deletes the machine and everything outside `~/drive`, by the docs. The docs name macOS 26.6.2, Xcode 27.2 and the iOS 27.2 Simulator, with Homebrew, Node, Python and CocoaPods installed. A session seen on 2026-12-15 was a virtual M5 Pro with 6 cores, 10 GB of memory and about 68 GB of free disk, with CMake and uv installed too. Read the session's `image` field and the file `~/NOMAC.md` on the Mac at the start, and size the job's compile jobs and link pool from them (see [batches](batches.md#memory-decides-the-parallelism-not-the-cores)).
- **Only the iOS simulator comes installed.** The tvOS, watchOS and visionOS runtimes install with `xcodebuild -downloadPlatform <platform>`, in billed minutes and on the small free disk, so tvOS and visionOS checks go to a bare-metal Mac (see [Apple platforms](apple-platforms.md#cloud-mac-day)).
- **The agent is an administrator.** The docs say that `sudo` needs no password, so `xcodebuild -runFirstLaunch` and `DevToolsSecurity -enable` work there.
- **The GPU is paravirtual.** GPU and browser-graphics results there are not evidence. A WebGL2 uniform-block crash seen on a session did not happen on a bare-metal Mac. GPU checks run on a real Mac or a real device (see [Apple platforms](apple-platforms.md#simulator-settings-and-inputs)).

## Price and limits

- **Price:** US$1.20 an hour, billed per minute of ready time, rounded to whole minutes with a one-minute minimum. Waiting in the queue and setup are free. Sessions seen on 2026-12-15 cost between US$0.04 and US$0.74 each.
- **Credit:** Prepaid top-ups of US$20, US$50, US$100 or US$200, which never expire. Nothing is charged automatically, and a create without credit fails with `402 insufficient_credit`. Buying credit is the person's step.
- **Sessions at once:** 1 before the account buys credit, 2 after, up to 5 on request and 10 once the account bought US$200 of credit in all. At most 5 starts wait in the queue, and more fail with `409 queue_full`. Plan two sessions at most unless the person raised the limit.
- **Defaults per session:** a maximum duration of 2 hours, an idle timeout of 10 minutes (from 60 to 3600 seconds) and a spend cap of US$5. Set all three on every create.
- **Commands through the API:** 5 minutes by default, 1 hour at most with `timeout_seconds`. Longer work runs in the background, as below.
- **Files:** 3 MiB per file read or write through the API, 2 GiB per file or folder through a link.

**A NoMac session or a bare-metal day.** A Scaleway `M4-M` day costs about €7, the price of about 6 hours of NoMac. So a day with more than about 5 hours of Mac work, or with GPU, tvOS, visionOS or CarPlay checks, goes to a bare-metal cloud Mac (see [cloud Macs, cheapest first](budget-and-quotas.md#cloud-macs-cheapest-first)). Short Apple-only work goes to NoMac, with no 24-hour lease and no stock to wait for.

## A third party's machine

NoMac runs the session on its own hosts, so treat the Mac as someone else's computer:

- **Send only public code and pushed branches.** Clone the public repository on the Mac and fetch the pushed branch. Never send a private repository, a bundle of unpushed work, a secret, a signing identity, an App Store Connect key or the cache credentials.
- **No remote compiler cache there.** The cache credentials stay off the machine, so builds start cold. A fresh build of a large C++ SDK slice took about 10 minutes. Count that in the estimate.
- **Never a CI runner.** A self-hosted runner, or NoMac's own CI service, would hand the repository's CI secrets to the machine. Keep NoMac out of every CI path.
- **Leave nothing behind.** Create every session with `access.drive` set to `"none"`, so no account drive keeps files between sessions. Leave NoMac's secret store and Apple connection unused for batch work.

## Credentials and the check

- **The key:** An API key that the person creates in NoMac's dashboard, kept in the shell profile as `NOMAC_API_KEY` like other secrets (see [controller setup](controller-setup.md#where-keys-live)). Every request sends it as `Authorization: Bearer <key>`, from the Python orchestrator, never on a command line.
- **The base address:** `https://nomac.app/api/v1`.
- **Read-only check:** `GET /mac/sessions` lists the account's sessions when the key works.

## A session, step by step

1. **Estimate.** Minutes × US$0.02, with the cold build counted. Check the month's spend and the credit left first (see [budget and quotas](budget-and-quotas.md#the-budget-routine)).
2. **Create.** `POST /mac/sessions` with an `Idempotency-Key` header and a body such as `{"limits": {"max_duration_seconds": 5400, "idle_timeout_seconds": 900, "spend_cap_microunits": 2000000}, "access": {"drive": "none"}}`. The spend cap counts millionths of a dollar, so `2000000` is US$2. The maximum duration is the session's self-destruct timer: the estimate plus a margin, as on other clouds. Add `access.public_key` only when the job uses SSH.
3. **An interrupted create.** Send the same request again with the same `Idempotency-Key` and the same body, or list the sessions first. A new key would start a second Mac.
4. **Wait for `ready`.** Repeat `GET /mac/sessions/<id>?wait=30` with an overall bound, such as 15 minutes. A queued session reports `waiting_for`, and one that cannot start fails with `queue_expired` or `capacity_unavailable`, at no charge.
5. **Run.** `POST /mac/sessions/<id>/jobs?wait=30` with an `Idempotency-Key` and a body such as `{"argv": ["zsh", "-lc", "git clone --depth 1 https://github.com/<owner>/<repo>.git repo"], "timeout_seconds": 600}`. Never resend a command whose answer was lost with a new key.
6. **Long work runs under `nohup`.** The idle timeout stops a session that sees no activity, and an API command lasts at most an hour. Start each long build in the background, such as `nohup uv run ~/<run name>-run.py results/<run name> > ~/run.log 2>&1 &`, and send a short command every few minutes, well inside the idle timeout, that reads the end of the log. The runner's `END` and `PASSED` or `FAILED` lines tell when it ends (see [the batch runner](batches.md#the-batch-runner-reports-failures-honestly)).
7. **Bring the results back.** Read small files with `GET /mac/sessions/<id>/files?path=<path>`, up to 3 MiB. For larger ones, `POST /mac/sessions/<id>/links` with `{"direction": "download", "path": "<folder>"}` returns a `download_url` once it is ready, and a folder comes as a zip. That address is a secret while it lives, so the orchestrator downloads it and never logs it.
8. **Stop and prove.** `DELETE /mac/sessions/<id>?confirm=true`, then repeat `GET /mac/sessions/<id>?wait=30` with a bound until the state is `stopped` and `cleanup_confirmed` is true. The docs warn that an answer that still says `stopping` is not a deletion receipt. Then `GET /mac/sessions` must show no session of the batch that is not stopped. Record the session's total cost from its stopped record in the tracker.

A minimal orchestrator in Python with uv, with the key from the environment and every wait bounded:

```python
# /// script
# requires-python = ">=3.11"
# ///

import json
import os
import time
import urllib.request
import uuid

BASE = "https://nomac.app/api/v1"


def call(method: str, path: str, body: dict | None = None, idempotent: bool = False) -> dict:
    headers = {"Authorization": f"Bearer {os.environ['NOMAC_API_KEY']}", "Content-Type": "application/json"}

    if idempotent:
        headers["Idempotency-Key"] = str(uuid.uuid4())

    data = json.dumps(body).encode() if body is not None else None
    request = urllib.request.Request(BASE + path, data=data, headers=headers, method=method)

    with urllib.request.urlopen(request, timeout=90) as response:
        return json.loads(response.read())


def wait_for(session_id: str, done, bound_seconds: int) -> dict:
    deadline = time.monotonic() + bound_seconds

    while time.monotonic() < deadline:
        answer = call("GET", f"/mac/sessions/{session_id}?wait=30")
        session = answer.get("session", answer)

        if done(session):
            return session

    raise TimeoutError(f"Session {session_id} did not reach the expected state within {bound_seconds} seconds.")
```

Keep the generated `Idempotency-Key` of a create in the orchestrator, and reuse it when the same create is sent again. The script creates with `call("POST", "/mac/sessions", body, idempotent=True)`, waits with `wait_for(session_id, lambda session: session["state"] == "ready", 900)` and stops with `call("DELETE", f"/mac/sessions/{session_id}?confirm=true")` followed by `wait_for(session_id, lambda session: session["state"] == "stopped" and session.get("cleanup_confirmed"), 600)`.

## Common mistakes

| Mistake | Fix |
| --- | --- |
| A long build stopped halfway, with the session stopped by its idle timeout | Run it under `nohup` and read its log every few minutes |
| A retried create started a second Mac | Resend with the same `Idempotency-Key`, or list the sessions first |
| A crash in WebGL2 or Metal on the session was taken for an engine bug | Reproduce it on a bare-metal Mac or a real device before acting on it |
| A tvOS or visionOS check waited for a runtime download | Plan tvOS and visionOS on a bare-metal Mac |
| The stop answered `stopping`, and the session was recorded as gone | Wait until `stopped` with `cleanup_confirmed` before the tracker says deleted |

## Sources

Checked on 2026-12-15: NoMac's [home page](https://nomac.app), [API reference](https://nomac.app/docs/api), [limits](https://nomac.app/docs/limits) and [agent guide](https://nomac.app/llms.txt). See [sources](sources.md#nomac) for the full record.
