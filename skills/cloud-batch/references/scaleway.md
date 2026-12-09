# Scaleway: Mac minis on Apple silicon, and Linux instances

Read this when the plan rents a cloud Mac and Scaleway is the cheapest provider with stock. A Scaleway Mac carries a full day of SSH work, an Xcode install without sudo and self-hosted CI runners. On the first delete after 24 hours, check each step and its proof listing before relying on the cleanup script. Commands come from the Scaleway CLI reference of version 2.68.0, the Apple silicon API in Scaleway's Go SDK and the Scaleway docs, checked on **2026-11-30** (see [sources](sources.md)). Prices are in euros, without tax.

The general rules of this skill apply unchanged: batches, fresh trees, honest exit status, a timer that ends the machine, a name that marks the session and proven cleanup.

## What Scaleway rents

- **Apple silicon as a Service:** A whole Mac mini, with macOS, for at least 24 hours, because Apple's license requires that minimum lease. The API refuses a delete before the server's `deletable_at` time.
- **Types listed by the CLI on 2026-11-30:** Zone `fr-par-1` listed `M1-M` (M1, 8 cores, 8 GB, 256 GB), `M2-M` (M2, 8 cores, 16 GB, 256 GB), `M4-S` (M4, 10 cores, 16 GB, 256 GB), `M4-SP` (16 GB, 512 GB) and `M4-M` (32 GB, 1 TB). Zone `fr-par-3` listed only `M1-M`. Every type showed `no_stock`, with a minimum lease of 1 day. No other zone answered for Apple silicon.
- **The docs disagree with that answer:** The CLI reference accepts only `fr-par-3` for most commands, and Scaleway's datasheet places M2, M2 Pro and M4 in `fr-par-1` and M1 in `fr-par-3`. The live answer of `server-type list` decides, so always read it on the day.
- **Hourly prices** are in [budget and quotas](budget-and-quotas.md#cloud-macs-cheapest-first).

## Check stock before any promise

Scaleway's stock runs out, and it changes within minutes: every type of a zone can show `no_stock`, and half an hour later one type can show `low_stock`. So:

1. Read the stock of both zones before planning a Mac day: `scw apple-silicon server-type list zone=fr-par-1 -o json` and the same with `zone=fr-par-3`. The `stock` field of each type is `no_stock`, `low_stock` or `high_stock`.
2. When the wanted type shows no stock, poll on a schedule, such as every 10 minutes, from a background task of the controller that notifies when the type shows stock. Never poll in a tight loop.
3. When the type shows stock, create the server at once, with the session, the image and the batches already prepared. Low stock can vanish before a second look.
4. Keep a fallback provider in the plan, such as an AWS Mac host, checked the same way: its host quota (`L-2CBA8B92` for mac-m4, see [budget and quotas](budget-and-quotas.md#quotas-ask-early)) and its zones (`aws ec2 describe-instance-type-offerings --location-type availability-zone --filters Name=instance-type,Values=mac-m4.metal`).
5. Never promise the person a Scaleway Mac day until stock shows. Report "no stock" plainly, with the fallback's cost.
6. When stock shows but the create fails because the account's quota for that type is zero, stop at once and tell the person which quota to raise. The **Quotas** tab of the Organization dashboard in the console shows the limit of each Apple silicon type per zone. Some types need a validated identity before their quota is above zero, and a higher quota comes from validating the identity or from a ticket to Scaleway support. The agent never changes account quotas, and stock can vanish while the request waits, so the person also decides whether to keep the watch running.

## Credentials and the CLI

- **Install:** `brew install scw` on macOS and Linux, `curl https://cli.scaleway.com/ | sh` on Linux, `choco install scaleway-cli` on Windows, or a release binary from the CLI's GitHub releases.
- **Sign-in:** An API key (access key and secret key) of an IAM application made for the batches, created by the person. Either run `scw init`, which writes the key into `~/.config/scw/config.yaml` (keep it mode 600 and out of every repository and dotfiles sync), or put `SCW_ACCESS_KEY`, `SCW_SECRET_KEY`, `SCW_DEFAULT_ORGANIZATION_ID` and `SCW_DEFAULT_PROJECT_ID` in the shell profile like other secrets (see [controller setup](controller-setup.md#where-keys-live)). Variables take priority over the file.
- **Least privilege:** A policy with `AppleSiliconFullAccess` and `SSHKeysFullAccess` on the batch project, and `ProjectReadOnly` and `BillingReadOnly` on the Organization. Add `InstancesFullAccess` only if Linux instances join the plan.
- **A project of its own for batches,** created by the person, since it is an account resource. Scaleway Mac minis take no tags at creation, so the project and the server name mark what the session made.
- **Read-only check:** `scw account project list` shows the projects when the key works. Then read the stock as above.

## Pick the image

The command `scw apple-silicon os list zone=fr-par-1 -o json` lists the images, each with an `xcode_version` field. Xcode comes preinstalled: macOS 26 with Xcode 26, macOS 27 with Xcode 27, macOS 15 Sequoia with Xcode 16 and macOS 14 Sonoma with Xcode 15 were listed. Pick the image whose Xcode has the same major version as the local Mac's Xcode, so the day needs no Xcode download and no Apple Account sign-in. The list also holds Linux images for Apple silicon (Fedora Asahi Remix), which skip the 24-hour macOS minimum on the types that offer them. Pass the chosen image's id as `os-id`. A macOS other than the type's default adds about an hour before delivery, by the docs.

## A Mac day, step by step

1. **SSH key.** The server takes the SSH public keys registered in IAM for its project. List them with `scw iam ssh-key list -o json`, and check in the Python script that a local public key, such as `~/.ssh/<project>-batch-<session>.pub`, equals one of their `public_key` values, by comparing the key type and the key text and printing only "match" or "no match", never the keys. If none matches, make a session key with `ssh-keygen -t ed25519 -N '' -C <project>-batch-<session> -f ~/.ssh/<project>-batch-<session>` and add it before the server exists with `scw iam ssh-key create name=<project>-batch-<session> public-key="$(cat ~/.ssh/<project>-batch-<session>.pub)" project-id=<batch project id>`.
2. **Create.** `scw apple-silicon server create type=M4-M name=<project>-batch-<session> os-id=<image id> zone=fr-par-1 project-id=<batch project id> -o json`. The commitment is 24 hours unless another is asked for. Never ask for `renewed_monthly` on a batch day: a delete then waits for the monthly anniversary, and a monthly commitment cannot go back to hourly billing. The answer starts with the status `starting`, and its `deletable_at` is the creation time plus 24 hours.
3. **Wait for the transient states to end.** Right after the create, `update` fails with "transient state error for resource 'option'" and the `current_state` of an ordering in progress. Wait first: `scw apple-silicon server wait <server id> zone=fr-par-1 timeout=90m`.
4. **Arm the end.** `scw apple-silicon server update <server id> zone=fr-par-1 schedule-deletion=true`, with the id as a positional argument. Scaleway then deletes the server by itself at `deletable_at`, the end of its minimum, so a dead session leaves nothing running. This is the Mac's self-destruct timer, the same as a timer that terminates a machine on other clouds. Set it as soon as the server leaves its transient states, and unset it (`schedule-deletion=false`) only to keep the server for more days, with the person's go.
5. **Check the server.** Read `status` (`ready`), `delivered` (`true`), `deletion_scheduled` (`true`), `deletable_at` and `ssh_username` from `scw apple-silicon server get <server id> zone=fr-par-1 -o json`, keeping only those fields. The `server list` command has no name filter, so a script finds the session's server by filtering the JSON of `scw apple-silicon server list zone=all -o json` by its name.
6. **Connect.** `ssh -i ~/.ssh/<project>-batch-<session> -o IdentitiesOnly=yes -o UserKnownHostsFile=~/.ssh/<project>-batch-<session>.known_hosts -o StrictHostKeyChecking=accept-new -o BatchMode=yes <ssh_username>@<ip>`, with the user and the address from the server's answer. The user in `ssh_username` is `m1`, which is also the default of `scw apple-silicon server ssh <server id>`.
7. **Run the day's batches,** prepared the day before, as in [Apple platforms](apple-platforms.md#cloud-mac-day). Sync results every minute. When hosted macOS jobs queue for hours, the Mac can also take them as a self-hosted runner of the repository for its whole lease, with the person's go (see [self-hosted runners](self-hosted-runners.md)).
8. **Delete and prove** after `deletable_at`, as below. Record the planned deletion time in the tracker as the machine's "ends at".

**The server's answer holds secrets.** The JSON of `create` and `get` carries `sudo_password` and a `vnc_url` with the remote desktop credentials inside it. Never print or save the raw answer. Parse it in a pipe, in the Python script, and keep only safe fields: the id, `name`, `status`, `zone`, `created_at`, `deletable_at`, `deletion_scheduled` and `ssh_username`. Nothing else reaches a log, a tracker or a chat. A command that needs `sudo` reads the password from stdin with `sudo -S`, sent through stdin of the SSH command like other secrets, never on a command line.

**No provider firewall is documented for the Mac minis.** The rule that opens SSH only from the caller's `/32` cannot be set at the provider, so SSH is reachable from the internet with key login. Say so in the plan, and keep the day short.

## First boot and tools

- Every macOS image comes with its Xcode (see [pick the image](#pick-the-image)), MacPorts, `fail2ban` for the remote desktop and `scw-agent`.
- **Dev OS,** a macOS image that follows the GitHub Actions macOS runner image, saves setup time when a job needs that toolset. It takes about 270 GB of disk and needs a type with at least 512 GB.
- Another Xcode installs without sudo into its own folder, such as Xcode 27.2 into `/Applications/Xcode_27.2.app` on macOS 27. The docs give no time for installing another Xcode version. Choose the image with the right Xcode instead. If an install cannot be avoided, measure it, record it in ⏱️ Measured Durations of the tracker, and start it first so the Mac never waits idle.
- FileVault cannot be turned on, since a locked disk would block SSH, and System Integrity Protection cannot be turned off.
- **Remote desktop (VNC)** only for a step that truly needs a screen. Its port is random, shown in the server's `vnc_port`. Changing the user's password also changes the VNC password.

## Simulators and a GUI login

A Scaleway Mac reached over SSH has no GUI login, and simulators and WindowServer need one:

1. **Log in once through remote desktop.** The server's `vnc_url` holds the credentials, so a small VNC client in the controller's Python reads it from the server's answer in a pipe and never prints it. The Mac's screen sharing asks for Apple Remote Desktop authentication, which the client must speak.
2. **Run the first-launch steps with sudo:** `sudo DevToolsSecurity -enable` and `sudo xcodebuild -runFirstLaunch`, with the password from `sudo_password` on stdin through `sudo -S`, as above. The second also brings CoreSimulator up to the version of the installed Xcode.
3. **Drive the simulators with XCUITest,** never with remote desktop clicks, which often do not reach the Simulator app.
4. **Create simulators only with the person's go.** Use the ones the image brings. A new one, such as a visionOS simulator after `xcodebuild -downloadPlatform visionOS`, waits for that go (see [device testing](device-testing.md#the-persons-own-devices)).

## Fill the lease

The lease is paid for 24 hours whether the Mac works or not, so queue work for all of it before it starts: the macOS jobs of CI as a self-hosted runner (see [self-hosted runners](self-hosted-runners.md)), UI suites on every simulator, GPU checks and Apple slices. To run checks by hand while runners are registered, drain one runner first, as [drain one runner](self-hosted-runners.md#drain-one-runner-for-checks-by-hand) shows, and bring it back after.

Plan the end an hour before `deletable_at`: delete the routing variable, remove the runners with a remove token on stdin, stop their LaunchAgents, then delete the server, prove it with the listings below and update the tracker (see [teardown](self-hosted-runners.md#teardown-before-the-machine-goes)).

## Delete and prove

```bash
scw apple-silicon server delete <server id> zone=fr-par-1
scw apple-silicon server get <server id> zone=fr-par-1
scw apple-silicon server list zone=all -o json
scw account project list-resources <batch project id>
scw iam ssh-key delete <ssh key id>
scw iam ssh-key list project-id=<batch project id>
```

- The delete works only after `deletable_at`. With scheduled deletion on, Scaleway deletes the server at that time by itself, and the explicit delete is the proof step.
- A deletion takes about 30 minutes. Repeat `server get` until it reports that the server is not found, with a time limit.
- The `server list` command must show no server named `<project>-batch-<session>`, and `list-resources` of the batch project must show nothing of the session.
- Remove the session's SSH key from the project, then delete its key and known_hosts files in `~/.ssh`.
- The cleanup script exits non-zero if anything is left (see [safety and cleanup](safety-and-cleanup.md#delete-everything-and-prove-it)).

## Spend and budget

- **Billing:** Hourly, as long as the server is assigned to the account, with the 24-hour minimum of the lease. A Mac day of `M4-S` at €0.22 an hour is about €5.30, and of `M4-M` at about €0.29 an hour about €7 (see [budget and quotas](budget-and-quotas.md#cloud-macs-cheapest-first)).
- **Spend:** Read the consumption, the tax and the invoices as [read the real bill](budget-and-quotas.md#scaleway) shows.
- **Budget alert,** only with the person's go: `scw billing budget create consumption-limit=<euros> enabled=true`, then `scw billing budget-alert create budget-id=<id> threshold=<value>`, then `scw billing budget-alert-notification create budget-alert-id=<id> email-addresses.0=<address>`. The console states thresholds as a percentage of the budget. Alerts count tax and discounts, while the consumption list leaves tax out, so the two never match exactly. Alerts warn and do not stop spending.

## Scaleway Linux instances

Instances take tags (`tags.0=<project>-batch-<session>`), such as `scw instance server create type=<type> image=ubuntu_noble zone=fr-par-1 tags.0=<project>-batch-<session>`. But the docs describe no setting that turns a shutdown from inside the machine into a terminate. A powered-off instance keeps billing its volumes and IP, and standby bills as a running instance. So a timer inside the machine cannot end it, and a machine with cloud keys breaks the safety rules. Keep batch Linux on AWS, Azure or Google Cloud spot machines, whose timers terminate, unless the person accepts deletion from the controller alone and the plan says so.

## Sources

Checked on 2026-12-14: [Organization quotas](https://www.scaleway.com/en/docs/organizations-and-projects/additional-content/organization-quotas/) and [manage quotas](https://www.scaleway.com/en/docs/organizations-and-projects/organization/manage-quotas/). Checked on 2026-11-30: the [Scaleway CLI](https://github.com/scaleway/scaleway-cli) README and its command references for [apple-silicon](https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/apple-silicon.md), [config](https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/config.md), [account](https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/account.md), [iam](https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/iam.md) and [billing](https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/billing.md), the [Apple silicon API of the Go SDK](https://github.com/scaleway/scaleway-sdk-go/blob/master/api/applesilicon/v1alpha1/applesilicon_sdk.go), and the Scaleway docs in their [source repository](https://github.com/scaleway/docs-content): Apple silicon concepts, FAQ, create, connect, delete, commitment, remote desktop, datasheet and Dev OS pages, the Instances FAQ, billing alerts and IAM permission sets. See [sources](sources.md) for the full record.
