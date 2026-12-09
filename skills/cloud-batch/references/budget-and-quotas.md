# Budget, spend checks, quotas and licensing

Read this when you split a budget, read what was spent, check the spend before a batch, set up alerts, request quotas, choose a licensed image or pick a cloud Mac. The spend checks were checked on **2026-12-09**, other prices and terms on **2026-11-26**, the Scaleway terms and the cloud Mac prices on **2026-11-30**, and the NoMac prices on **2026-12-15** (see [sources](sources.md)). They change, so check them again before a plan.

## The budget routine

1. Ask for the hard monthly limit and split it per provider (an example split is in [interview and plan](interview-and-plan.md#split-the-budget)).
2. Every day, and before the first batch of the day, read the month's spend from each provider's billing data, as [read the real bill](#read-the-real-bill) shows. This billed figure is the source of truth.
3. Add only what the billing data does not hold yet: the sessions of today and of the day before that the provider has not posted, and the machines running now with their timers. Mark that part `estimate`.
4. Estimate the next batch: price per hour × hours × machines, plus disks, public IPs, transfer and per-call charges.
5. The daily allowance is the share left ÷ the days left in the month. A batch that would pass it waits for the next day, or goes to the person with its estimate.
6. Compare the billed machine hours with the tracker's log of sessions, as [check the bill against the log](#check-the-bill-against-the-log) shows.
7. Report the spend each day, as [report the spend](#report-the-spend) shows. Stop when a share runs out.

Never let the month's figure be a sum of your own batch estimates. Such a sum leaves out the tax, the disks, the transfer and any session that was never logged, and it drifts further from the bill every day. For example, a tracker that adds estimates to a billed figure from the first day of the month can show US$99.81 on day 9 while the bill is US$172.91: US$21.02 of tax, US$6.13 of disks and transfer, and hours the log counted short.

Cut cost first with free CI, the person's own machines, spot capacity, prepared images and a remote compiler cache so sessions are short.

## Costs of typical sessions

Session costs at the prices of 2026-11-30, as first estimates to replace with your own numbers. Check the price pages again before a plan.

| Machine | Price | Typical sessions |
| --- | --- | --- |
| AWS `c8i.8xlarge` (32 vCPU, 64 GiB), on-demand Linux | About US$1.50 an hour | 680 minutes cost about US$17, and 208 minutes about US$5.20 |
| AWS `c8i.4xlarge` (16 vCPU, 32 GiB), on-demand Linux | About US$0.75 an hour | A smaller machine for a load test or a short line |
| Scaleway `M4-M` Mac mini (32 GB, 1 TB) | About €0.29 an hour | About €7 for its 24-hour minimum |
| NoMac virtual Mac | US$1.20 an hour, billed per minute | Sessions of 2026-12-15 cost US$0.04 to US$0.74 each |
| AWS Device Farm, a focused round on real phones | US$0.17 a device minute | One round on a few Android phones cost about US$10.5 |

Long sessions are where on-demand prices add up: a 680-minute on-demand session costs as much as several days of spot batches. Try spot first, and keep the session to what free CI does not run. Many short on-demand batches in one day add up too: eleven batches in a day can bill 44 machine hours, about US$66.

## Read the real bill

Each provider has one place that holds the billed figure. Read it with the person's credentials from their usual place, and never write a figure that you did not read there as `billed`.

### AWS

Cost Explorer must be turned on once by the person, in the Billing and Cost Management console, and its first data takes about a day to appear. Until then, `ce` calls fail, so use the tracker's estimates and say so in the report. Each request costs US$0.01, and each page of a long answer is a request of its own, so read the bill with the three calls below once a day, never in a loop.

**The month by service.** The `End` date is exclusive, so set it to the day after today:

```bash
aws ce get-cost-and-usage --time-period Start=2026-12-01,End=2026-12-10 --granularity MONTHLY --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE
```

The sum of every group is the month's bill so far, tax included. Read every group, not only the largest. A batch account usually shows these services:

| Service | What it holds |
| --- | --- |
| `Amazon Elastic Compute Cloud - Compute` | The instance hours, on-demand and spot |
| `EC2 - Other` | The disks, with the IOPS and throughput bought above the gp3 baseline, snapshots and data transfer |
| `Tax` | The sales tax or VAT of the month, which the person pays too |
| `Amazon Virtual Private Cloud` | The public IPv4 addresses |
| `Amazon Simple Storage Service` | Buckets, such as a compiler cache bucket on AWS |
| `AWS Cost Explorer` | The US$0.01 of each request |

**The kinds of charges.** Group by `RECORD_TYPE` to split `Usage`, `Tax` and `Credit`. A credit is negative and lowers the bill:

```bash
aws ce get-cost-and-usage --time-period Start=2026-12-01,End=2026-12-10 --granularity MONTHLY --metrics UnblendedCost --group-by Type=DIMENSION,Key=RECORD_TYPE
```

**The hours of each day.** Ask for the daily usage and cost of each usage type:

```bash
aws ce get-cost-and-usage --time-period Start=2026-12-01,End=2026-12-10 --granularity DAILY --metrics UsageQuantity UnblendedCost --group-by Type=DIMENSION,Key=USAGE_TYPE
```

| Usage type | Meaning |
| --- | --- |
| `BoxUsage:<type>` | Hours of on-demand instances of that type |
| `SpotUsage:<type>` | Hours of spot instances of that type |
| `EBS:VolumeUsage.gp3` | Disk space, in GB-months |
| `EBS:VolumeP-IOPS.gp3` and `EBS:VolumeP-Throughput.gp3` | IOPS and throughput bought above the gp3 baseline |
| `DataTransfer-Out-Bytes` | Data sent out to the internet, such as results synced home |
| `NoUsageType` | Charges without usage, such as the tax |

The `UsageQuantity` metric adds numbers without looking at their units, so read it per usage type, never as a total. A usage type can carry a region prefix, such as `USE2-BoxUsage:c8i.8xlarge` outside us-east-1.

**What the answer means.** Each result has `Estimated: true` while the month is open, and its numbers can still change until the invoice. Cost Explorer holds usage up to the previous day, and some data arrives more than 24 hours late, so today's sessions and part of yesterday's are missing. Daily data can put the whole month's tax on one day, such as the first day of the month, so a daily total is not a daily cost.

**A forecast, when the person asks for one:**

```bash
aws ce get-cost-forecast --time-period Start=2026-12-09,End=2027-01-01 --granularity MONTHLY --metric UNBLENDED_COST
```

The `Start` date must be today or earlier. The forecast follows the month's past pattern, so it reads batch spend badly. Prefer the billed figure plus the planned batches.

### Azure

- The Cost analysis page of the portal shows the person the same numbers.
- There is no `az costmanagement query` command. Call the Cost Management Query REST API with `az rest --method post --url "https://management.azure.com/subscriptions/<id>/providers/Microsoft.CostManagement/query?api-version=<current version>" --body @query.json`. Take the current version from the reference page of the Query API. It was `2026-06-01` on 2026-12-09.
- This body asks for the month so far, per day and per service:

```json
{"type": "Usage", "timeframe": "MonthToDate", "dataset": {"granularity": "Daily", "aggregation": {"totalCost": {"name": "PreTaxCost", "function": "Sum"}}, "grouping": [{"type": "Dimension", "name": "ServiceName"}]}}
```

- The `PreTaxCost` column leaves the tax out, so the invoice is higher by the tax of the person's country.
- The command `az consumption usage list` lists usage too, but the whole `az consumption` group is in Preview.

### Google Cloud

- The Billing reports page of the console shows the person the month.
- For a query, the person turns on Cloud Billing export to BigQuery once. Data loads throughout the day. A multi-region dataset gets the current and previous month added back, and a regional one does not.
- Read the month per service with `bq query --use_legacy_sql=false`:

```sql
SELECT service.description AS service, ROUND(SUM(cost) + SUM(IFNULL((SELECT SUM(c.amount) FROM UNNEST(credits) c), 0)), 2) AS total FROM `<project>.<dataset>.gcp_billing_export_v1_<account id>` WHERE invoice.month = '202612' GROUP BY service ORDER BY total DESC
```

- Credits are negative amounts in `credits`, so the total adds them. Rows of tax carry `cost_type = 'tax'`.

### Scaleway

- The command `scw billing consumption list billing-period=<YYYY-MM>` gives the month's consumption, without tax.
- The command `scw billing consumption list-taxes billing-period=<YYYY-MM>` gives the month's tax.
- The command `scw billing invoice list` lists the closed months with their totals.
- The details of the Mac lease are in [Scaleway](scaleway.md#spend-and-budget).

### NoMac

- Credit is prepaid, and nothing is charged automatically. The dashboard shows the credit left.
- Each stopped session reports its total cost, so the orchestrator records it in the tracker's 📜 Batch Log when the session stops (see [NoMac](nomac.md#a-session-step-by-step)).

### CI and Xcode Cloud

- GitHub shows the minutes of private repositories on the billing page of the account or organization. Public repositories use standard runners for free.
- Xcode Cloud shows its compute hours on the usage page of App Store Connect (see [Xcode Cloud](xcode-cloud.md#compute-hours-and-budget)).

## Check the bill against the log

The daily hours of each usage type must match the sessions in the tracker's log, day by day.

1. For each day, add the minutes of the logged sessions of each machine type and market.
2. Compare that with `BoxUsage:<type>` and `SpotUsage:<type>` of the same day.
3. A difference of more than about an hour means a session that was never logged, a session that ran longer than its log says, or a machine that still runs.
4. List the provider's resources by the session tag at once. Delete anything left over, and prove it (see [safety and cleanup](safety-and-cleanup.md#delete-everything-and-prove-it)).
5. Correct the log with the billed figures, and write `billed` on each corrected row.

## Report the spend

Give the person short, plain numbers:

- The billed figure of each provider, with the date of its data.
- What the billed figure is made of: machines, disks and transfer, tax, and the rest.
- What the bill does not hold yet: today's sessions and the machines running now, each with its timer and its estimate.
- The share left, the days left, the daily allowance, and the month's end at the current pace.
- Any gap between the bill and the log, and what it was.

Example of a day-9 report:

| Item | Amount |
| --- | --- |
| Machines | US$144.18 |
| Disks and transfer | US$6.13 |
| Tax | US$21.02 |
| Storage, public IPs and Cost Explorer | US$1.58 |
| **Billed so far** | **US$172.91** |
| Not yet posted: today's two batches and one machine running until 23:20 | About US$19, an estimate |
| Left of a US$220 share for 22 days | About US$28, so about US$1.30 a day |

A share left this small means no new paid machine without the person's go.

## Budget alerts

Offer one monthly budget alert per provider, created only with the person's go, since it is an account resource. Use alerts at 50 %, 80 % and 100 % of the provider's share, unless the person wants other levels:

| Provider | How | Cost |
| --- | --- | --- |
| AWS | AWS Budgets: `aws budgets create-budget --account-id <id> --budget file://budget.json --notifications-with-subscribers file://notifications.json`, with e-mail alerts | Budgets and their alerts are free. Budgets update up to three times a day |
| Azure | A Cost Management budget with e-mail alerts, in the portal or through the Budgets REST API. The command `az consumption budget create` is in Preview and has no notification option at subscription level | Free |
| Google Cloud | `gcloud billing budgets create --billing-account=<id> --display-name=<name> --budget-amount=100USD --threshold-rule=percent=0.5 --threshold-rule=percent=0.8 --threshold-rule=percent=1.0` | Free |
| Scaleway | Run `scw billing budget create`, then `budget-alert create` and `budget-alert-notification create` ([Scaleway](scaleway.md#spend-and-budget)). Alerts count tax, the consumption list does not | Free |

Alerts only warn. They arrive late and do not stop spending. The plan's own check before every batch is what keeps spend inside the limit.

## Billing granularity

| Provider | Documented terms |
| --- | --- |
| AWS Linux and Windows instances, on-demand and spot | Per second, with a 60-second minimum |
| AWS Mac dedicated host | A 24-hour minimum allocation, then per second |
| Azure VMs | Billed while allocated. A deallocated VM bills only its disks and any public IP. The docs checked do not state a per-second rule for current sizes |
| Google Cloud VMs | Per second, with a 1-minute minimum |
| Scaleway Mac mini | Hourly, with a 24-hour minimum lease, while the server is assigned to the account |
| NoMac virtual Mac | Per minute of ready time, rounded to whole minutes, with a one-minute minimum. Queue and setup time are free |

## Spot capacity

| Provider | How it works |
| --- | --- |
| AWS spot | A two-minute interruption notice, best effort, in instance metadata (`/latest/meta-data/spot/instance-action`) and as an EventBridge event. Pick the cheapest zone, then the next zone, then on-demand ([AWS](aws.md#spot-first)) |
| Azure Spot VMs | Create them with `az vm create --priority Spot --eviction-policy Deallocate --max-price -1`. With `-1`, the VM is never evicted for price and never billed above the standard rate. Eviction comes with up to 30 seconds of notice. Suits Linux batches |
| Google Cloud Spot VMs | Create them with `--provisioning-model=SPOT`. The default notice is 0 seconds plus up to 30 seconds for a shutdown script. Spot prices can change up to once a day |

The persistent Windows GPU VM on Azure stays a regular VM, because it keeps a prepared disk and must not vanish in the middle of a batch.

Long jobs on spot capacity need checkpoints: split them into steps whose results sync as each ends.

## Quotas: ask early

Quota requests take from hours to days. Check the quotas during the interview with read-only commands, and file requests before the first batch that needs them, with the person's go.

**AWS** quotas count vCPUs, and spot quotas are separate from on-demand quotas:

| Quota | Code | Default seen |
| --- | --- | --- |
| Running On-Demand Standard (A, C, D, H, I, M, R, T, Z) instances | `L-1216C47A` | 5 |
| Running On-Demand G and VT instances | `L-DB2E81BA` | 0 |
| All Standard (A, C, D, H, I, M, R, T, Z) Spot Instance Requests | `L-34B43A08` | 5 |
| All G and VT Spot Instance Requests | `L-3819A6DF` | 0 |
| Running Dedicated mac-m4 Hosts | `L-2CBA8B92` | 0 |

Read one with `aws service-quotas get-service-quota --service-code ec2 --quota-code <code>`. Request with `aws service-quotas request-service-quota-increase --service-code ec2 --quota-code <code> --desired-value <n>`. A new account starts with 0 for both G and VT quotas, on-demand and spot, so GPU batches wait until an increase arrives. Request both early.

**Azure** quotas count vCPUs per VM family per region, and GPU families often start at 0. Read them with `az vm list-usage --location <region> -o table`. Find the family name of a size with `az vm list-skus --location <region> --size <size> --query "[].family" -o tsv`. Raise one with `az quota update --resource-name <family> --scope /subscriptions/<id>/providers/Microsoft.Compute/locations/<region> --limit-object value=<n> --resource-type dedicated`, after registering `Microsoft.Quota`. A quota of 8 vCPUs holds one 8-vCPU GPU machine at a time, so Linux and Windows GPU runs go one after the other.

**Google Cloud:** regional CPU quotas, GPU quotas per model and region (such as `GPU_FAMILY:NVIDIA_L4`, and `PREEMPTIBLE_NVIDIA_L4_GPUS` for spot) and a global "GPUs (all regions)" quota. Read them in the Quotas page, with `gcloud compute regions describe <region>`, or with Cloud Quotas.

**Device Farm:** 5 metered automation devices at once and 2 remote access devices by default, both adjustable.

## Licensing

- **Windows 11 on Azure** with `--license-type Windows_Client` states that the person holds eligible rights: Microsoft 365 E3, E5, A3, A5, F3 or Business Premium, Windows Enterprise E3 or E5, Windows VDA E3 or E5, or Windows Education A3 or A5. Ask. Without those rights, use a Windows Server image, whose license is in the hourly price (the Windows price of a size is higher than its Linux price).
- **Windows on AWS:** License-included Windows Server instances cost more per hour than Linux.
- **Windows client on Google Cloud:** Google provides no Windows client images, only bring-your-own-license on sole-tenant nodes. Use Windows Server images there.
- **Licenses for macOS:** Apple's license allows macOS only on Apple hardware, with up to two extra virtual copies per Mac, and leasing for at least 24 consecutive hours. That is why every provider that rents a whole Mac bills it for at least 24 hours.
- **Device Farm and the stores:** Test builds are signed with the person's own team, and the store terms apply.

## Cheaper or free options before renting

- **CI the person already has.** Standard GitHub-hosted runners, Linux, Windows and macOS alike, are free for public repositories, so for a public repository they are the main gate (see [CI and caches](ci-and-cache.md#free-ci-as-the-main-gate)). Their concurrency is limited, such as 20 jobs at once with at most 5 on macOS on the Free plan. For private repositories, GitHub bills per minute: macOS minutes cost about 10 times Linux minutes (US$0.062 against US$0.006 a minute on 2026-11-26), so use macOS runners only for Apple jobs.
- **Xcode Cloud:** 25 compute hours a month are included with the Apple Developer Program, counted per task, not wall time (see [Xcode Cloud](xcode-cloud.md#compute-hours-and-budget)).
- **Google's Developer Device Platform** (Device Run), in Preview on 2026-11-26: a cheaper device lab for real-hardware checks on Android and iOS, not a replacement for local simulators and emulators (see [Google Device Run](google-device-run.md)). Firebase Test Lab is deprecated and shuts down on September 30, 2027, so do not plan new work on it.
- **Third-party device clouds,** with their own prices. List them for the person to evaluate, and do not sign up for them.
- **Spare machines and devices** of the person: no hourly cost.
- **Docker on the local machine** for Linux reproduction, while the local build lock has room (see [local machines](local-machines.md#the-daily-machine-must-never-freeze)).

## Cloud Macs, cheapest first

A cloud Mac comes last in the machine order. When the plan needs one, pick the cheapest provider that has stock on the day. Every provider that rents a whole Mac bills at least 24 hours, because Apple's license requires it, so price a Mac by the day. Prices seen on 2026-11-30, to check again before any spend:

| Provider and machine | Price | One 24-hour day | Monthly plan |
| --- | --- | --- | --- |
| GitHub-hosted macOS runner, public repository | Free | Free | Free, within the concurrency limits |
| NoMac virtual Mac, by the minute (seen on 2026-12-15) | US$1.20 an hour | Not needed: no minimum | Prepaid credit |
| Scaleway M1 | €0.11 an hour | About €2.65 | From €75 |
| Scaleway M2 | €0.17 an hour | About €4.10 | |
| Scaleway M2 Pro | €0.21 an hour | About €5.05 | |
| Scaleway M4 | €0.22 an hour | About €5.30 | From €149 |
| Scaleway higher M4 tiers, such as `M4-M` | €0.24 and €0.29 an hour, `M4-M` at €0.29 | About €5.75 and €6.95 | |
| AWS EC2 `mac2-m2.metal` (us-east-1) | About US$0.878 an hour | About US$21 | |
| AWS EC2 `mac-m4.metal` (us-east-1) | About US$1.23 an hour | About US$30 | |
| MacinCloud, shared managed plan | From about US$1 an hour | | Dedicated from US$49 |
| MacStadium, dedicated M4 | | | US$149 |
| My Remote Mac, dedicated M4 | | | US$85 |

- **Minutes or a day.** A virtual Mac by the minute has no lease, so short Apple-only work costs cents. Past about 5 to 6 hours of Mac work in a day, a Scaleway day costs less, and it brings a real GPU and room for tvOS and visionOS (see [NoMac](nomac.md#price-and-limits)).
- **Days or a month.** A monthly plan pays off only when the Mac would run more days than its monthly price divided by the daily price. A Scaleway M4 day costs about €5.30, so its €149 month pays off only near 28 days. An AWS M4 day costs about US$30, so a US$85 to US$149 monthly Mac beats AWS from about 3 to 5 days a month.
- **Stock and quota first.** Cloud Mac stock runs out, at times in every zone of every provider at once, and a quota can be zero for a model: an AWS Mac host needs a host quota and a zone that offers the type, and a Scaleway account can hold a quota of zero for a Mac type. Check both before planning the day, keep the other provider as the fallback, and promise nothing until one of them has capacity. When neither has stock, watch the stock on a timer from a background task. When stock appears but the quota blocks the order, stop and tell the person which quota to raise in the provider's console, because the agent never changes account quotas (see [Scaleway](scaleway.md#check-stock-before-any-promise)).
- **A shared managed Mac** is a user account on a Mac that the provider runs. It suits builds that need no administrator rights, not UI tests or system settings.
- **Sign-ups are the person's call.** List MacinCloud, MacStadium and similar services for the person to evaluate, and do not sign up for them.

## Sources

Checked on 2026-12-15: NoMac's [API reference](https://nomac.app/docs/api) and [limits](https://nomac.app/docs/limits). Checked on 2026-12-09: [GetCostAndUsage](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html), [GetDimensionValues](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetDimensionValues.html), [GetCostForecast](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostForecast.html), [Cost Explorer pricing](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/), the [Azure Cost Management Query API](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage), [Cloud Billing export to BigQuery](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery) and the [Scaleway CLI billing commands](https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/billing.md). Checked on 2026-11-30: the [Scaleway CLI billing commands](https://github.com/scaleway/scaleway-cli/blob/main/docs/commands/billing.md), the Scaleway Apple silicon pages and the cloud Mac prices listed in [sources](sources.md#scaleway-and-cloud-mac-prices). Checked on 2026-11-26: [GetCostAndUsage](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html), [Cost Explorer pricing](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/), [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html), [EC2 instance quotas](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-quotas.html), [Azure Cost Management Query API](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage), [Azure budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets), [az quota](https://learn.microsoft.com/en-us/cli/azure/quota), [Azure Spot VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms), [Google Cloud budgets](https://docs.cloud.google.com/billing/docs/how-to/budgets), [Google Cloud Spot VMs](https://docs.cloud.google.com/compute/docs/instances/spot), [Windows 11 multitenant hosting rights](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/windows-desktop-multitenant-hosting-deployment), [macOS Tahoe license](https://www.apple.com/legal/sla/docs/macOSTahoe.pdf), [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions), [Xcode Cloud](https://developer.apple.com/xcode-cloud/) and the [Test Lab deprecation FAQ](https://firebase.google.com/docs/test-lab/migrate-faq). See [sources](sources.md) for the full record.
