# Sources and open limits

Every provider command, price, limit and variable name was checked against the official pages below on **2026-11-26**, the Scaleway, GitHub concurrency and cloud Mac facts on **2026-11-30**, the agent usage commands on **2026-12-01**, the self-hosted runner, EBS resizing and batch-shell facts on **2026-12-02**, the block of work commands on **2026-12-08**, the spend checks on **2026-12-09**, the development machine, SSH identity, temporary folder and Scaleway quota facts on **2026-12-14**, and the NoMac, spot best practice, workflow timeout, runner remove token, `run-as` and Automotive user facts on **2026-12-15**. The Scaleway commands match the Scaleway CLI 2.68.0. The costs of typical AWS and Scaleway sessions are in [budget and quotas](budget-and-quotas.md#costs-of-typical-sessions). No project names, hosts, accounts or credentials are kept.

The dates record when the facts were checked. They do not promise that prices or limits stay the same. Only maintenance the user asks for changes the stored facts.

## AWS EC2 and account services

| Source | Used for |
| --- | --- |
| [SpotMarketOptions](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_SpotMarketOptions.html), [interruption behavior](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/interruption-behavior.html) | One-time spot with terminate, no maximum price |
| [Instance-initiated shutdown](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_ChangingInstanceInitiatedShutdownBehavior.html) | The `shutdown` command terminates, `halt` does not |
| [Key pairs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/create-key-pairs.html) | Key type ed25519 for Linux only, tags on key pairs |
| [Nested virtualization](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-ec2-nested-virtualization.html) | The setting `NestedVirtualization=enabled`, supported families, Android emulator use |
| [EC2 error codes](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/errors-overview.html), [spot limits](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-limits.html), [instance quotas](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-quotas.html) | Fallback errors, quota names, codes and defaults |
| [describe-spot-price-history](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-spot-price-history.html) | Zone price ordering |
| [Ubuntu images on AWS](https://ubuntu.com/aws/docs/aws-how-to/instances/find-ubuntu-images/), [SSM parameters for AMIs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-systems-manager-parameter-to-find-AMI.html) | The public parameter path and `resolve:ssm:` |
| [General Purpose gp3 volumes](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html) | Baseline and limits of IOPS and throughput |
| [Deregister an AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/deregister-ami.html) | `--delete-associated-snapshots` |
| [GetCostAndUsage](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html), [GetDimensionValues](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetDimensionValues.html), [GetCostForecast](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostForecast.html), [Cost Explorer pricing](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/), [Cost Explorer data](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-exploring-data.html), checked on 2026-12-09 | Exclusive end date, the `SERVICE`, `RECORD_TYPE` and `USAGE_TYPE` groups, `UsageQuantity` added without units, `Estimated`, a forecast that starts today or earlier, US$0.01 per request, data up to the previous day |
| [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html), [Budgets pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/) | Alerts are delayed and free |
| [EC2 Mac](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-mac-instances.html), [stopping a Mac](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/mac-instance-stop.html) | 24-hour minimum, families, scrubbing time |
| [EC2 pricing](https://aws.amazon.com/ec2/pricing/), [VPC pricing](https://aws.amazon.com/vpc/pricing/) | Per-second billing, Mac host prices, c8i and g4dn on-demand prices, US$0.005 per public IPv4 hour |
| [Spot interruption notices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html) | Two-minute best-effort warning |
| [NVIDIA GRID drivers](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/nvidia-GRID-driver.html) | The driver buckets and supported families |
| [ECS setup guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/get-set-up-for-amazon-ecs.html) | The service `checkip.amazonaws.com` for the caller's `/32` |
| [authorize-security-group-ingress](https://docs.aws.amazon.com/cli/latest/reference/ec2/authorize-security-group-ingress.html) | SSH rule syntax and where tags apply |
| [AWS CLI environment variables](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html), [install](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) | Variable names, `AWS_REGION` order, install commands |

## AWS Device Farm

| Source | Used for |
| --- | --- |
| [Developer guide](https://docs.aws.amazon.com/devicefarm/latest/developerguide/welcome.html), [endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/devicefarm.html) | The `us-west-2` Region, concurrency, 150-minute limits, upload size, retention |
| [Pricing](https://aws.amazon.com/device-farm/pricing/) | Device minute, slot, trial and desktop browser prices |
| [Create a run](https://docs.aws.amazon.com/devicefarm/latest/developerguide/how-to-create-test-run.html), [schedule-run](https://docs.aws.amazon.com/cli/latest/reference/devicefarm/schedule-run.html), [CreateUpload](https://docs.aws.amazon.com/devicefarm/latest/APIReference/API_CreateUpload.html), [Upload](https://docs.aws.amazon.com/devicefarm/latest/APIReference/API_Upload.html), [Run](https://docs.aws.amazon.com/devicefarm/latest/APIReference/API_Run.html), [StopRun](https://docs.aws.amazon.com/devicefarm/latest/APIReference/API_StopRun.html), [DeleteProject](https://docs.aws.amazon.com/devicefarm/latest/APIReference/API_DeleteProject.html) | The self-cleaning run, statuses and results, billing of stopped runs |
| [ListDevices](https://docs.aws.amazon.com/devicefarm/latest/APIReference/API_ListDevices.html), [virtual devices](https://docs.aws.amazon.com/devicefarm/latest/developerguide/virtual-devices.html) | Filters, availability values, physical and virtual devices |
| [XCTest UI](https://docs.aws.amazon.com/devicefarm/latest/developerguide/test-types-ios-xctest-ui.html), [custom environment hosts](https://docs.aws.amazon.com/devicefarm/latest/developerguide/custom-test-environments-hosts.html), [test spec](https://docs.aws.amazon.com/devicefarm/latest/developerguide/custom-test-environment-test-spec.html), [variables](https://docs.aws.amazon.com/devicefarm/latest/developerguide/custom-test-environment-variables.html) | IPA layouts, re-signing, hosts, `DEVICEFARM_*` variables |
| [Desktop browser testing](https://docs.aws.amazon.com/devicefarm/latest/testgrid/what-is-testgrid.html) | Selenium desktop browsers |

## Azure

| Source | Used for |
| --- | --- |
| [NGads V620 series](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ngadsv620-series), [Azure Retail Prices API](https://prices.azure.com/api/retail/prices) | Size facts, regions, Linux, Windows and spot prices, disk and IP prices |
| [AMD driver setup for Windows](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/n-series-amd-driver-setup), [AMD GPU extension](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/hpccompute-amd-gpu-windows), [Linux AMD driver](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/azure-n-series-amd-gpu-driver-linux-installation-guide) | Driver paths and the extension's conflicting notes |
| [Trusted launch](https://learn.microsoft.com/en-us/azure/virtual-machines/trusted-launch), [multitenant hosting rights](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/windows-desktop-multitenant-hosting-deployment) | Trusted launch flags, Windows 11 license rights |
| [States and billing](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing), [az vm](https://learn.microsoft.com/en-us/cli/azure/vm) | Deallocate against stop, power state codes, auto-shutdown |
| [Run Command](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/run-command) | Runs as SYSTEM, output and time limits |
| [Public IP addresses](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses), [NIC IP config](https://learn.microsoft.com/en-us/cli/azure/network/nic/ip-config), [NSG rules](https://learn.microsoft.com/en-us/cli/azure/network/nsg/rule) | IP and rule commands and defaults |
| [Cost Management Query API](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage), checked on 2026-12-09, [budgets tutorial](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets) | The API version, the body of a month-to-date query, `PreTaxCost`, budgets |
| [az quota](https://learn.microsoft.com/en-us/cli/azure/quota), [Spot VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms), [Dv5](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dv5-series), [Network Watcher](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-create) | Quota updates, spot, nested virtualization, automatic Network Watcher |
| [OpenSSH for Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse), [key management](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement) | Server install and administrators' keys |
| [Automatic logon](https://learn.microsoft.com/en-us/troubleshoot/windows-server/user-profiles-and-logon/turn-on-automatic-logon), [Autologon](https://learn.microsoft.com/en-us/sysinternals/downloads/autologon), [Privacy CSP](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy), [Experience CSP](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience) | Autologon values, the LSA secret and the policies with their editions |
| [schtasks create](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks-create), [Set-WinUserLanguageList](https://learn.microsoft.com/en-us/powershell/module/international/set-winuserlanguagelist), [input locales](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/default-input-locales-for-windows-language-packs), [Dev Drive](https://learn.microsoft.com/en-us/windows/dev-drive/) | Interactive tasks, language lists, IME ids, Dev Drive |
| [Azure CLI install](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux?pivots=apt), [built-in roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles) | Install commands and role names |

## Google Cloud

| Source | Used for |
| --- | --- |
| [Spot VMs](https://docs.cloud.google.com/compute/docs/instances/spot), [limit VM run time](https://docs.cloud.google.com/compute/docs/instances/limit-vm-runtime), [instances create](https://docs.cloud.google.com/sdk/gcloud/reference/compute/instances/create) | Spot, termination action, time limit, notice |
| [G-series GPU VMs](https://docs.cloud.google.com/compute/docs/gpus/create-gpu-vm-g-series), [N1 GPU VMs](https://docs.cloud.google.com/compute/docs/gpus/create-gpu-vm-general-purpose) | GPU flags and maintenance policy |
| [Nested virtualization](https://docs.cloud.google.com/compute/docs/instances/nested-virtualization/overview) | Supported series and limits |
| [Custom images](https://docs.cloud.google.com/compute/docs/images/create-custom), [labels](https://docs.cloud.google.com/compute/docs/labeling-resources), [firewall rules create](https://docs.cloud.google.com/sdk/gcloud/reference/compute/firewall-rules/create), [OS Login](https://docs.cloud.google.com/compute/docs/oslogin/set-up-oslogin) | Images, labels, firewall syntax, expiring keys |
| [VM pricing](https://cloud.google.com/compute/vm-instance-pricing), [Spot pricing](https://cloud.google.com/spot-vms/pricing), [network pricing](https://cloud.google.com/vpc/network-pricing), [disk and image pricing](https://cloud.google.com/compute/disks-image-pricing) | Billing granularity and prices |
| [Budgets](https://docs.cloud.google.com/billing/docs/how-to/budgets), [BigQuery export](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery), checked on 2026-12-09 | Alerts, the export loaded through the day, the backfill of multi-region datasets, spend queries |
| [OS details](https://docs.cloud.google.com/compute/docs/images/os-details), [gcloud properties](https://docs.cloud.google.com/sdk/docs/properties), [install](https://docs.cloud.google.com/sdk/docs/install) | No Windows client images, `CLOUDSDK_*` variables, install |
| [Test Lab deprecation FAQ](https://firebase.google.com/docs/test-lab/migrate-faq), [Developer Device Platform](https://cloud.google.com/products/developer-device-platform) | Test Lab shutdown date and its Preview replacement |

## Xcode Cloud, Device Run and GitHub-hosted runners

| Source | Used for |
| --- | --- |
| [Xcode Cloud overview](https://developer.apple.com/xcode-cloud/), [plans](https://developer.apple.com/xcode-cloud/get-started/), [usage data](https://developer.apple.com/documentation/xcode/reviewing-xcode-cloud-usage-data) | Included hours, paid plans, how hours count |
| [Setting up a project](https://developer.apple.com/documentation/xcode/setting-up-your-project-to-use-xcode-cloud), [first workflow](https://developer.apple.com/documentation/xcode/configuring-your-first-xcode-cloud-workflow), [workflow strategy](https://developer.apple.com/documentation/xcode/developing-a-workflow-strategy-for-xcode-cloud) | Requirements, repository hosts, roles, Integrate menu |
| [Workflow reference](https://developer.apple.com/documentation/xcode/xcode-cloud-workflow-reference), [start conditions](https://developer.apple.com/documentation/xcode/configuring-start-conditions), [actions](https://developer.apple.com/documentation/xcode/configuring-your-xcode-cloud-workflow-s-actions) | Workflow parts, two test phases, secrets |
| [Custom build scripts](https://developer.apple.com/documentation/xcode/writing-custom-build-scripts), [environment variables](https://developer.apple.com/documentation/xcode/environment-variable-reference), [dependencies](https://developer.apple.com/documentation/xcode/making-dependencies-available-to-xcode-cloud) | The `ci_scripts` names and limits, variables, packages |
| [Xcode Cloud release notes](https://developer.apple.com/xcode-cloud/release-notes/) | The visionOS test known issue, address ranges |
| [Xcode Cloud API](https://developer.apple.com/documentation/appstoreconnectapi/xcode-cloud-workflows-and-builds), [API tokens](https://developer.apple.com/documentation/appstoreconnectapi/generating-tokens-for-api-requests) | Build runs, actions, artifacts, JWT claims |
| [WWDC22 session 110361](https://developer.apple.com/videos/play/wwdc2022/110361/) | Parallel platforms, fresh simulators, test plan timeouts |
| [GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners), [larger runners](https://docs.github.com/en/actions/reference/runners/larger-runners), [runner pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing), [limits](https://docs.github.com/en/actions/reference/limits), [runner-images](https://github.com/actions/runner-images) | Labels, hardware, prices, 6-hour jobs, concurrency, Xcode versions, no nested virtualization on Apple silicon |
| [Device Run Android](https://docs.cloud.google.com/developer-device-platform/device-run/android-instrument), [Device Run iOS](https://docs.cloud.google.com/developer-device-platform/device-run/ios), [quickstart](https://docs.cloud.google.com/developer-device-platform/quickstart), [gcloud release notes](https://docs.cloud.google.com/sdk/docs/release-notes) | Commands, tracks, roles, `--target-app`, result bucket |

## Scaleway and cloud Mac prices

Checked on 2026-11-30.

| Source | Used for |
| --- | --- |
| [Scaleway CLI README](https://github.com/scaleway/scaleway-cli), [config](https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/config.md), [init](https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/init.md), [CLI v2.68.0 release](https://github.com/scaleway/scaleway-cli/releases/tag/v2.68.0) | Install commands, `scw init`, the config file path, `SCW_*` variables and their priority |
| [scw apple-silicon](https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/apple-silicon.md) | The commands `server create`, `list`, `get`, `wait`, `update schedule-deletion`, `delete`, `ssh`, `server-type list`, `os list`, zone arguments, commitment types |
| Scaleway CLI 2.68.0 output, 2026-11-30 | The command `scw account project list` as the credential check, stock that changed from `no_stock` to `low_stock` within about 30 minutes, `os list` with `xcode_version`, IAM SSH keys reaching the server, the `m1` user, secrets in the `create` answer, the `starting` status, the transient-state error of an early `update`, `server wait`, `schedule-deletion`, no name filter on `server list` |
| [Apple silicon API in the Go SDK](https://github.com/scaleway/scaleway-sdk-go/blob/master/api/applesilicon/v1alpha1/applesilicon_sdk.go) | Server fields (`deletable_at`, `deletion_scheduled`, `delivered`, `sudo_password`, `vnc_url`, `ssh_username`), stock values, the 24-hour default commitment, no tags at creation |
| [scw account](https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/account.md), [scw iam](https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/iam.md), [scw billing](https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/billing.md) | The commands `project list`, `project list-resources`, SSH keys of a project, consumption, its tax with `list-taxes`, invoices, budgets and their alerts |
| Scaleway docs in their [source repository](https://github.com/scaleway/docs-content): Apple silicon concepts, FAQ, create, connect over SSH, remote desktop, delete, commitment plan, datasheet, Dev OS and the cannot-delete troubleshooting page | 24-hour minimum lease, delete after 24 hours, about 30 minutes to delete, about 1 hour more for a non-default macOS, preinstalled tools, Dev OS disk needs, FileVault and SIP limits, random VNC port, types per zone in the datasheet |
| The same repository: Apple silicon changelog entries of 2023-11-08, 2025-01-27, 2025-04-07 and 2025-05-22 | The `fr-par-3` API zone for M1, the M4 launch prices and the monthly plans |
| The same repository: IAM permission sets, billing alerts, Instances FAQ | The permission sets `AppleSiliconFullAccess`, `SSHKeysFullAccess`, `ProjectReadOnly`, `BillingReadOnly`, alerts with tax, power-off and standby billing of instances |
| [Scaleway Apple silicon pricing](https://www.scaleway.com/en/pricing/apple-silicon/) | Hourly and monthly prices |
| [EC2 pricing](https://aws.amazon.com/ec2/pricing/), [EC2 Mac instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-mac-instances.html), [describe-instance-type-offerings](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instance-type-offerings.html) | AWS Mac host prices and the zone check |
| [GitHub Actions limits](https://docs.github.com/en/actions/reference/limits) | Concurrent jobs per plan, 5 macOS jobs at once, 6-hour jobs |
| The [macOS Sequoia license](https://www.apple.com/legal/sla/docs/macOSSequoia.pdf), section 3 | The 24-hour minimum lease that Scaleway cites |

## NoMac

Checked on 2026-12-15.

| Source | Used for |
| --- | --- |
| [NoMac home page](https://nomac.app) | Real macOS on Apple silicon by the minute, Xcode and the preinstalled tools, the default idle stop and maximum duration, a spend cap on every session, a fresh Mac deleted at stop |
| [NoMac API reference](https://nomac.app/docs/api) | The base address `https://nomac.app/api/v1`, the bearer key, `POST /mac/sessions` with `limits` and `access`, `Idempotency-Key` and its retry rules, `GET /mac/sessions/<id>?wait=` from 0 to 50 seconds, `DELETE` with `confirm=true`, jobs with `argv` and `timeout_seconds`, files up to 3 MiB, links with `direction` up to 2 GiB, queue failures without charge, US$1.20 an hour billed per minute of ready time, the credit top-ups |
| [NoMac limits](https://nomac.app/docs/limits) | Sessions at once (1, then 2 after buying credit, 5 on request, 10 after US$200), 5 queued starts, a 2-hour default with no maximum, an idle timeout from 60 to 3600 seconds, a US$5 default spend cap, commands of 1 hour at most |
| [NoMac agent guide](https://nomac.app/llms.txt) | Virtual Macs, macOS 26.6.2 with Xcode 27.2 and the iOS 27.2 Simulator, other runtimes through `xcodebuild -downloadPlatform`, `~/NOMAC.md` and the `image` field, `sudo` without a password, `access.drive` set to `"none"`, deletion of everything outside `~/drive` at stop, `cleanup_confirmed`, `NOMAC_API_KEY` |
| NoMac sessions of 2026-12-15 | A virtual M5 Pro with 6 cores, 10 GB of memory and about 68 GB of free disk, CMake and uv installed, no tvOS or visionOS simulator, the idle stop of a long build and the `nohup` route, a cold build of a large C++ SDK slice in about 10 minutes, sessions that cost US$0.04 to US$0.74, a WebGL2 uniform-block crash that a bare-metal Mac did not show |

## Self-hosted runners

Checked on 2026-12-02. The macOS behavior is that of a Scaleway `M4-M` Mac mini with macOS 27 and Xcode 27.2, registered to a public GitHub repository.

| Source | Used for |
| --- | --- |
| [Secure use of GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use) | Self-hosted runners "should almost never be used for public repositories", no clean machine per job, keep sensitive data to a minimum, just-in-time runners and reused hardware |
| [Repository Actions settings](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository), [Actions permissions REST API](https://docs.github.com/en/rest/actions/permissions) | The approval options for fork pull request workflows, the default for first-time contributors, the warning for self-hosted runners, and `fork-pr-contributor-approval` with its three values |
| [Add self-hosted runners](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners), [self-hosted runner REST API](https://docs.github.com/en/rest/actions/self-hosted-runners) | The one-hour registration token, `C:\actions-runner` and administrator rights for a Windows service, list, register, remove, delete and just-in-time endpoints |
| [Configure the runner as a service](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/configure-the-application) | The script `svc.sh` on Linux and macOS, the `needrestart` line, the Windows service commands |
| [Self-hosted runners reference](https://docs.github.com/en/actions/reference/runners/self-hosted-runners), [apply labels](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/apply-labels) | Jobs wait for a matching runner and fail after 24 hours queued, `--ephemeral`, automatic updates, Docker for container actions, `--labels` |
| [Contexts](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts), [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) | The `vars` context in `runs-on`, `runner.environment`, self-hosted runners listed as free usage |
| The [actions/runner v2.338.2](https://github.com/actions/runner/releases/tag/v2.338.2) release and its source: the `config` usage text, `env.sh` and the macOS `svc.sh` template | Package names, SHA-256 in the release notes, `--unattended`, `--replace`, `--work`, `--no-default-labels`, `--ephemeral`, `--runasservice`, the `.path` and `.env` files, the macOS LaunchAgent |
| [Advanced usage of setup-python](https://github.com/actions/setup-python/blob/main/docs/advanced-usage.md#using-setup-python-with-a-self-hosted-runner), [actions/python-versions installers](https://github.com/actions/python-versions/tree/main/installers) | The variables `AGENT_TOOLSDIRECTORY` and `RUNNER_TOOL_CACHE`, the fixed macOS path, `sudo installer` on macOS, no sudo on Linux, administrator rights and 7-Zip on Windows |
| Runner behavior on the macOS 27 Mac mini, 2026-12-02 | The registration token through SSH stdin, the checked download, two instances on a 10-core Mac, `nohup` without sudo, `.path` and `.env`, the `mkdir: /Users/runner` failure, `setup-python` guarded by `runner.environment` with `uv python install 3.15 --default`, the missing `aws` and `zstd`, the AWS CLI per-user installer failing over SSH with `PKInstallErrorDomain` code 201 and the `pkgutil --expand-full` route that worked, zstd v1.6.0 built from its checked tarball, the zsh `:h` modifier in `scp`, restarts after `.env` and `.path` changes, the routing variable and its matrix expression, runs that keep their queued label, branches and reruns that keep their commit's workflow, the CoreSimulator failure, `pgrep -f Runner.Worker`, the teardown listings, the approval policy read as `first_time_contributors` and set to `all_external_contributors`, a full macOS SDK job of a run started by hand passing end to end on the runner in 13.5 minutes, and two instances taking the 10 macOS jobs of a full matrix one per instance at a time |
| [AWS CLI install guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), [uv CLI reference](https://docs.astral.sh/uv/reference/cli/#uv-python-install), [zstd releases](https://github.com/facebook/zstd/releases), [zsh modifiers](https://zsh.sourceforge.io/Doc/Release/Expansion.html#Modifiers) | The macOS per-user install with `CurrentUserHomeDirectory` and `choices.xml`, the Linux `-i` and `-b` options, `--default` of `uv python install`, the zstd tarballs with their `.sha256` files, history modifiers such as `:h` after a parameter |
| [Self-hosted runner REST API](https://docs.github.com/en/rest/actions/self-hosted-runners), checked on 2026-12-15 | `POST /repos/<owner>/<repo>/actions/runners/remove-token`, a token of one hour for `./config.sh remove --token` |
| A Scaleway Mac day as a self-hosted runner, 2026-12-15 | Jobs whose `runs-on` named a hosted label stayed on hosted runners after the routing variable was set, hosted macOS jobs of a new Xcode label failing with "The job was not acquired by Runner of type hosted even after multiple attempts", draining one runner with `launchctl bootout` for checks by hand, the teardown order an hour before the lease ended, a GUI login through remote desktop with Apple Remote Desktop authentication, remote desktop clicks that did not reach the Simulator app, `sudo` for `DevToolsSecurity -enable` and `xcodebuild -runFirstLaunch` |
| [Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash), [sha256sum](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html), [interactive services](https://learn.microsoft.com/en-us/windows/win32/services/interactive-services) | The hash checks on Windows and Linux, services outside the desktop session |

## Caches, CI and tools

| Source | Used for |
| --- | --- |
| [S3 storage for sccache](https://github.com/mozilla/sccache/blob/main/docs/S3.md), [configuration](https://github.com/mozilla/sccache/blob/main/docs/Configuration.md), [v0.14.0 release](https://github.com/mozilla/sccache/releases/tag/v0.14.0) | Variables, R2 settings, `SCCACHE_BASEDIRS` |
| [R2 pricing](https://developers.cloudflare.com/r2/pricing/), [lifecycles](https://developers.cloudflare.com/r2/buckets/object-lifecycles/), [API tokens](https://developers.cloudflare.com/r2/api/tokens/) | Prices, no egress fee, expiry rules, bucket-scoped tokens |
| [CMAKE_LANG_COMPILER_LAUNCHER](https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_COMPILER_LAUNCHER.html), [JOB_POOLS](https://cmake.org/cmake/help/latest/prop_gbl/JOB_POOLS.html) | Launcher generators, link pools |
| [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions), [secure use](https://docs.github.com/en/actions/reference/security/secure-use), [gh environment](https://cli.github.com/manual/gh_help_environment) | Per-minute rates, self-hosted runners and public repositories, `GH_TOKEN` |
| [Xcode Cloud](https://developer.apple.com/xcode-cloud/), [macOS Tahoe license](https://www.apple.com/legal/sla/docs/macOSTahoe.pdf) | 25 included hours, macOS virtualization and leasing terms |
| [Installing uv](https://docs.astral.sh/uv/getting-started/installation/), [Android variables](https://developer.android.com/tools/variables) | Install commands for uv, `ANDROID_HOME` |
| [Emulator command line](https://developer.android.com/studio/run/emulator-commandline), [emulator console](https://developer.android.com/studio/run/emulator-console), [ADB](https://developer.android.com/tools/adb), [permission controller layout](https://android.googlesource.com/platform/packages/modules/Permission/+/refs/heads/main/PermissionController/res/layout/grant_permissions.xml) | Headless flags and GPU modes, console sensors, shell commands, button ids |
| [Vulkan loader architecture](https://github.com/KhronosGroup/Vulkan-Loader/blob/main/docs/LoaderInterfaceArchitecture.md), [running Weston](https://wayland.pages.freedesktop.org/weston/toc/running-weston.html) | The variable `VK_DRIVER_FILES`, Weston backends and idle time |
| [SwiftShader in Chrome](https://chromium.googlesource.com/chromium/src/+/main/docs/gpu/swiftshader.md), [GPU in headless Chrome](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/docs/gpu/using-gpu-hardware-in-headless-chrome.md) | Software WebGL opt-in, `--enable-gpu` |
| [Preparing for iPhone Duo](https://developer.apple.com/documentation/technologyoverviews/preparing-your-app-for-iphone-duo) | Device Hub sets the fold posture, Xcode 27.1 |
| [Modify an EBS volume](https://docs.aws.amazon.com/ebs/latest/userguide/requesting-ebs-volume-modifications.html), [monitor a modification](https://docs.aws.amazon.com/ebs/latest/userguide/monitoring-volume-modifications.html), [extend the file system](https://docs.aws.amazon.com/ebs/latest/userguide/recognize-expanded-volume-linux.html) | Growing a root disk online, `growpart` on a full disk, `resize2fs` |
| [APT bug 754103](https://lists.debian.org/deity/2020/03/msg00005.html) | The option `DPkg::Lock::Timeout`, which the `apt-get` man page does not describe |
| [Bash pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html), [zsh options](https://zsh.sourceforge.io/Doc/Release/Options.html) | A pipe's status without `pipefail`, no word splitting in zsh |
| [Issue 9491 of actions/runner-images](https://github.com/actions/runner-images/issues/9491) | The `vm.mmap_rnd_bits=28` sanitizer workaround |
| [Issue 3110 of botocore](https://github.com/boto/botocore/issues/3110) | The empty `AWS_PROFILE` error, which no AWS page documents |

## Rounds of many lines, browsers and devices

Checked on 2026-12-15.

| Source | Used for |
| --- | --- |
| [EC2 Spot best practices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html) | A capacity pool is one type in one zone, flexibility across types and zones, spot not recommended for work that cannot stand an interruption |
| [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) | A job's default `timeout-minutes` of 360, and `timeout-minutes` on each step |
| [proc_pid_stat(5)](https://man7.org/linux/man-pages/man5/proc_pid_stat.5.html), [ptrace(2)](https://man7.org/linux/man-pages/man2/ptrace.2.html) | The stopped state `T` and a process stopped under a tracer |
| [run-as source](https://android.googlesource.com/platform/system/core/+/refs/heads/main/run-as/run-as.cpp), [Automotive system user](https://source.android.com/docs/automotive/users_accounts/user_system) | The usage `run-as <package-name> [--user <uid>] <command>` for a debuggable package, the headless system user in the background |
| Rounds of 2026-12-15 | Two spot machines of one region reclaimed at the same minute after about 1 hour and about 9.5 hours, a load of about 50 on 16 vCPUs with several lines attached, delegated agents that ended their turn to wait and never woke, a rerun script that assumed a running emulator, a pinned tool release rebuilt under the same version, a headless Chrome stopped by a group SIGTERM that stayed in state `T` (once in 9 runs before the fix, 40 of 40 passes after), apps of the Automotive emulator as user 10 and a crash of its gfxstream Vulkan driver on debug object names, a Device Farm round on Android 17 phones that lost the on-screen keyboard after a rotation for about US$10.5 |

## General tool references

These pages describe well-known commands that the references use. Checked on 2026-11-26.

| Source | Used for |
| --- | --- |
| [git bundle](https://git-scm.com/docs/git-bundle), [git worktree](https://git-scm.com/docs/git-worktree) | Bundles, `verify`, `list-heads`, fresh worktrees |
| [Ninja manual](https://ninja-build.org/manual.html), [CMAKE_JOB_POOL_LINK](https://cmake.org/cmake/help/latest/variable/CMAKE_JOB_POOL_LINK.html) | The option `-k 0`, link pools |
| [Scripts with uv](https://docs.astral.sh/uv/guides/scripts/) | The inline `requires-python` header of the examples |
| [GCC overall options](https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html), [Clang command line](https://clang.llvm.org/docs/ClangCommandLineReference.html) | The flags `-ffile-prefix-map`, `-fsyntax-only` and the warning flags |
| [flock](https://man7.org/linux/man-pages/man1/flock.1.html) | The Linux build lock |
| [workflow_dispatch](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows), [gh run](https://cli.github.com/manual/gh_run) | Manual runs and watching them |
| [Compute Engine IAM roles](https://docs.cloud.google.com/compute/docs/access/iam), [Azure CLI sign-in](https://learn.microsoft.com/en-us/cli/azure/authenticate-azure-cli) | Roles and standard sign-in |
| [XCUIAutomation](https://developer.apple.com/documentation/xcuiautomation), [GCVirtualController](https://developer.apple.com/documentation/gamecontroller/gcvirtualcontroller), [UI Automator](https://developer.android.com/training/testing/other-components/ui-automator), [UI Automation](https://learn.microsoft.com/en-us/windows/win32/winauto/entry-uiauto-win32) | Test frameworks named in device testing |
| [SendInput](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput), [ChangeDisplaySettings](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-changedisplaysettingsw), [Install-Language](https://learn.microsoft.com/en-us/powershell/module/languagepackmanagement/install-language), [protecting the autologon password](https://learn.microsoft.com/en-us/windows/win32/secauthn/protecting-the-automatic-logon-password) | Windows desktop session details |
| [Microsoft console host source](https://github.com/microsoft/terminal) | The undocumented `conhost.exe --headless` switch |

Apple command names (`simctl`, `devicectl`, `xcodebuild`, `automationmodetool`) and XCUITest API availability were read from the help text, man pages and SDK headers of Xcode 27.2.

## Blocks of work

Checked on 2026-12-08. The block of 5 to 10 tasks is a working rule that the person can change. [Working in small batches](https://dora.dev/capabilities/working-in-small-batches/) supports small, separate commits and work finished within a day, and warns that grouping work before testing delays feedback. The block keeps the commits small and separate, groups only the gates, and stays under 10 tasks so its feedback still arrives within about a day. The [git commit](https://git-scm.com/docs/git-commit) page documents `--fixup`, and the [git rebase](https://git-scm.com/docs/git-rebase) page documents `--autosquash`. Together they move each fix into the commit that caused the failure.

## Development machine, SSH and temporary folders

Checked on 2026-12-14.

| Source | Used for |
| --- | --- |
| [git worktree](https://git-scm.com/docs/git-worktree), [git fetch](https://git-scm.com/docs/git-fetch) | One tree per line, fetched at the head of its pushed branch |
| [sccache configuration](https://github.com/mozilla/sccache/blob/main/docs/Configuration.md) | One cache server whose `SCCACHE_BASEDIRS` lists every line's tree |
| [ssh_config](https://man.openbsd.org/ssh_config), [sshd_config](https://man.openbsd.org/sshd_config) | `IdentitiesOnly`, and `MaxAuthTries` with its default of 6 |
| `/System/Library/LaunchDaemons/com.apple.bsd.dirhelper.plist` of macOS | The daily cleaning of temporary folders, with `CLEAN_FILES_OLDER_THAN_DAYS` set to 3 |
| [tmpfiles.d](https://www.freedesktop.org/software/systemd/man/latest/tmpfiles.d.html) | The ages after which Linux removes temporary files |
| [Scaleway Organization quotas](https://www.scaleway.com/en/docs/organizations-and-projects/additional-content/organization-quotas/), [manage quotas](https://www.scaleway.com/en/docs/organizations-and-projects/organization/manage-quotas/) | The Quotas tab, Apple silicon limits per zone and how they rise |
| [EC2 error codes](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/errors-overview.html) | `InsufficientHostCapacity` for Mac hosts |

## Agent usage limits

Checked on 2026-12-01. In Claude Code, `timeout 60 claude -p "/usage"` from a scratch folder prints the weekly line, a line per model and the usage hints, with no request to the model. The other commands in [the agent's usage limit](agent-usage-limits.md) come from each client's official docs.

| Source | Used for |
| --- | --- |
| [Claude Code costs](https://code.claude.com/docs/en/costs) | What `/usage` shows on a plan, and the last known values it shows when the usage service is rate limited |
| [Claude Code authentication](https://code.claude.com/docs/en/authentication) | Where the sign-in is stored, `CLAUDE_CONFIG_DIR` per account and `CLAUDE_CODE_OAUTH_TOKEN` |
| [Claude Code scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks) | Session tasks fire only while the session runs and is idle, stop when it exits, and each fire uses usage |
| [Usage and Cost API](https://platform.claude.com/docs/en/manage-claude/usage-cost-api) | The usage and cost endpoints of Console organizations, the Admin API key, and who cannot create one |
| [Antigravity getting started](https://antigravity.google/docs/getting-started?tab=cli) | The `/usage` command shows credit consumption and quota limits, and `agy -i` opens an interactive session |
| [Kimi Code slash commands](https://moonshotai.github.io/kimi-cli/en/reference/slash-commands.html), [providers](https://moonshotai.github.io/kimi-cli/en/configuration/providers.html) | The `/usage` command shows quota usage on the Kimi Code platform, and `/login` saves the key in `~/.kimi/config.toml` |
| [Gemini CLI commands](https://geminicli.com/docs/reference/commands/), [authentication](https://geminicli.com/docs/get-started/authentication/), [reference](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/cli-reference.md) | The `/stats model` command shows quota information, the sign-in methods, and `-i` stays interactive |
| [Kiro slash commands](https://kiro.dev/docs/reference/slash-commands/), [authentication](https://kiro.dev/docs/getting-started/authentication/) | The `/usage` command shows usage and the credits left, the sign-in methods and `KIRO_API_KEY` |

## Unresolved limits

- Device Farm's public pages name no device models. Confirm the phones named in [Device Farm](device-farm.md) with `list-devices`.
- The commands `am stack remove`, `appops ... android:mock_location`, the `immersive_mode_confirmations` setting and `conhost.exe --headless` are not in the public docs. Check them on the target version.
- Azure does not document whether auto-shutdown deallocates, or a per-second billing rule for current sizes. The scripts deallocate and check explicitly.
- Microsoft's driver pages disagree on whether the AMD extension supports NGads V620. Both paths are given.
- Check the g4dn Windows and D2s_v5 prices in the provider's price list before a budget.
- The SwiftShader 4 and 5 versions of the emulator images, the `notificationSourcesDidInstall` log record and `--idle-time=0` disabling Weston's idle timeout are not described in the docs.
- AWS publishes no current spot price list, so spot prices come from `describe-spot-price-history` on the day.
- Xcode Cloud's docs state no maximum run time per action, no concurrency limit and no exact API key role for starting builds, and list no API request that cancels a build.
- Device Run is in Preview. Check its prices on the product page before a budget.
- Scaleway's sources disagree about zones. The CLI reference accepts only `fr-par-3` for most Apple silicon commands, the datasheet places M2, M2 Pro and M4 in `fr-par-1`, and the CLI answered in `fr-par-1` with five types and in `fr-par-3` with `M1-M` alone on 2026-11-30. The live `server-type list` decides. The `M4-SP` type that the CLI listed is not in the datasheet.
- Scaleway's hourly prices on 2026-11-30 put M1, M2 Pro, M4 and the M4 tier at €0.29, and a 2025 changelog gave €0.49 for the M4 Pro tier. Check the pricing page before a budget.
- The prices of MacinCloud, MacStadium and My Remote Mac are from 2026-11-30. Check their own pages before a budget.
- A Scaleway Mac works through a full day of SSH work, an Xcode install and self-hosted runners. Delete it after `deletable_at` as the docs describe and prove it with the listings. Choose an image with the right Xcode, because the docs give no time for installing another one.
- The Scaleway docs describe no setting that turns a shutdown inside an instance into a terminate, so the Linux instances cannot meet the timer rule from inside the machine.
- The Scaleway CLI does not state the unit of a budget alert's `threshold`. The console states it as a percentage of the budget.
- Clients whose docs show no readout of the plan's limit on 2026-12-01 are left out of the table: OpenAI Codex, whose `/status` shows the session's token usage and whose `/usage` shows token activity, GitHub Copilot, whose `/usage` shows the session's metrics, Qwen Code, whose `/stats` shows tokens and estimated cost, OpenCode, whose CLI page lists no `stats` command, and Cursor Agent. No documented terminal command prints the usage and exits for Antigravity, Kimi Code, Gemini CLI or Kiro CLI, and the docs do not say where Antigravity, Gemini CLI and Kiro CLI keep their sign-in.
- GitHub says approval settings do not remove the risk of a self-hosted runner on a public repository.
- The AWS CLI per-user installer fails over SSH without a GUI session. The AWS docs do not describe this, and the `pkgutil --expand-full` route is not an AWS-documented install.
- That a Windows runner service cannot run desktop tests follows from Microsoft's description of services outside the interactive session.
- The `config.sh` usage text shows no way to pass the registration token except as an argument, so the token is in the machine's process list while `config.sh` runs.
- HTTP 618 on GitHub release downloads is not a documented status code. Treat it as a failed download and retry.
- NoMac's docs name no CPU, memory or system disk for a session. Read `~/NOMAC.md` and the `image` field at the start of each session.
- The "not acquired" failure of hosted macOS jobs, the crash handler of Chrome that attaches with `ptrace`, and the gfxstream crash on Vulkan debug names are not described in their vendors' docs.
- Android's docs do not give the user id that Automotive apps run as. Read it with `am get-current-user` on the image in use.
