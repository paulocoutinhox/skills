# CI workflow and job naming

## Naming contract

This is the collection's preferred style, not a vendor limit. The entrypoint defines the short-name convention. Separate workflow identity, job/step identity, human display name, and individual run identity. Choose familiar names and only the dimensions needed to distinguish actual results: Dart (Linux), Dart (macOS), Native (thread), Native (address, undefined), Python (3.13). Prefer actual user-facing platform names to runner labels, but retain the real runner in configuration. Steps may use short verbs such as Checkout, Setup Python, Install, Build, Test, Upload. Log messages carry detailed explanations.

Use the provider's actual identifier grammar: lowercase kebab-case is a preference where valid, not a replacement for underscores when required by a provider. GitHub job IDs start with a letter or underscore and contain letters, digits, hyphens or underscores; other providers have different rules. Never make two required check identities ambiguous. Group jobs by purpose and permission boundary, not merely by visual appearance.

## CI design before writing YAML

Determine which tasks are required on pushes, PRs/MRs, tags, scheduled/manual runs or protected releases. Follow the repository's branch model; do not add PR triggers to a main-only project. Separate read-only verification from publishing/deployment jobs with write credentials. Prefer the same native build and test commands locally and in CI. Inspect real toolchain versions, lockfiles, runner constraints, cache keys and build artifacts. Do not invent a build command, CI service or matrix combination. Use cloud-batch for runner/cost planning and package skills for registry-specific trust rules if available.

Use job dependencies only for real data/control dependencies. Keep independent jobs parallel when appropriate. Choose fail-fast deliberately: disabling it can preserve matrix diagnostic coverage, but increases compute. A cache is an optimization, not a build artifact or a source of truth. Key caches by relevant platform/toolchain/lock inputs; avoid secret-bearing or untrusted shared caches. Pass the exact built artifacts between authorized stages and verify their identity and integrity before publishing. Separate mutable deployment environments from ordinary check names. For release jobs, verify trigger scope, secrets, environment protections, concurrency and duplicate-publication behavior. Do not deploy or publish just to validate configuration.

## GitHub Actions

Files go in .github/workflows/. The top-level name is the display name, the jobs map key is the stable ID used by needs and expressions, jobs.<job_id>.name is the visible job name, and run-name names a particular execution. Keep run-name short and only set it when it adds useful context. A matrix may use expressions in the job name. For example, these are excerpts of a real workflow structure, not a complete runnable workflow:

```yaml
name: Test
jobs:
  dart:
    name: Dart (${{ matrix.platform }})
    strategy:
      fail-fast: false
      matrix:
        include:
          - platform: Linux
            runner: ubuntu-latest
          - platform: macOS
            runner: macos-latest
    runs-on: ${{ matrix.runner }}
```

The excerpt separates readable platform labels from runner fields. Add the actual trigger and steps before using it; runner labels are illustrative, not a promise of availability. Do not derive unsupported platform aliases by guessing the runner name. Use stable IDs and actual project steps. Prefer a display-name-only change when sufficient. A rename of a file, job ID or display name can affect reusable callers, needs, outputs, badges, status checks, rulesets and APIs differently. Required checks need the actual observed check name and expected app. Inspect the current rules and use a coordinated authorized update rather than disabling checks. Avoid duplicate required job names across workflows. A workflow skipped by path or branch filtering can leave a required check pending; a job skipped by its condition or dependency may not block merging. Host merge eligibility does not prove tests passed. For an aggregate required job use an appropriate always-running condition (GitHub always() with needs when appropriate), explicitly evaluate dependency results and reject failures, cancellations or unexpected skips. Allow only deliberately optional skips. If the repository uses a merge queue, inspect whether required workflows also need the merge_group event. If settings cannot be inspected, retain protected names and describe the required handoff.

Validate YAML and GitHub-specific schema using the project's configured validator or actionlint if available; check actual workflow results by commit. Use minimal permissions, immutable action pins according to policy, safe handling of untrusted pull-request code and explicit deployment approval. Do not expose secrets to forks or put untrusted input directly into shell code. Never execute untrusted PR code or trust its artifacts in a privileged pull_request_target or workflow_run context. Treat artifacts as untrusted data and validate integrity, provenance and inputs; never execute untrusted artifacts with elevated credentials. Use the least privilege needed, review action pins and reusable workflows, avoid persisted checkout credentials when unnecessary, and grant id-token: write only to jobs that require an authorized OIDC operation. Preserve triggers, concurrency policy, matrix, artifacts, caches, timeouts, and test scope during naming changes.

## GitLab CI/CD

The usual entry file is .gitlab-ci.yml. The workflow:name key labels a pipeline; top-level job keys are job names. Stages order work and needs defines dependencies. Include files, extends, rules, parallel/matrix and references must retain their meaning. Use short unique keys; quote keys when syntax requires. Illustrative structure for a project with a real make test target and suitable runner/image:

```yaml
workflow:
  name: Test
stages: [test]
python:
  stage: test
  script:
    - make test
```

Runner tags select runners; they are not display labels or Git release tags. Do not rename them cosmetically. Use CI Lint or the project's supported validation and inspect the actual pipeline graph. Check protected branches/tags, approvals, dependencies, reports and external status consumers. A workflow rule can prevent a tag or branch pipeline even if individual job rules allow it.

## Bitbucket Cloud Pipelines

The usual root file is bitbucket-pipelines.yml. The pipelines selectors default, branches, pull-requests, tags and custom determine entry conditions. Custom keys identify manual/scheduled pipelines, while stage and step name fields are shown in the UI. Keep names compact and preserve selectors. Illustrative example for a project whose build entrypoint is make. Check that the actual image contains the tools:

```yaml
pipelines:
  default:
    - step:
        name: Build
        script:
          - make build
```

Check the configured build image, services, caches, artifacts, parallel steps, deployment environments, branch restrictions, schedules and permissions. Do not rename deployment environments or runner labels for appearance. Use the provider's configuration validator and inspect the actual step results. An external commit build status has its own key and name; preserve consumers.

## Other CI systems

Apply the same naming principle to the real system, not GitHub YAML copied elsewhere. In Jenkins, inspect the Jenkinsfile and actual stage labels, shared libraries, job configuration and downstream references. In Azure Pipelines, separate stage/job identifiers and displayName; keep valid identifier syntax and preserve dependsOn, templates, conditions and deployment environment names. Use the configured pipeline file and verify the real pipeline graph. In other CI systems, use their documented identifiers, triggers and validation tools. No universal badge endpoint is implied.

## Safe rename map

For each change, record old and new file path, workflow name, job ID, display name and observed check identity. Search references in YAML, scripts, reusable calls, status API consumers, README badges, branch/ruleset checks, registry OIDC publisher settings and external notifications. A filename can be part of a trusted publisher identity even when the display name is cosmetic. If a hosted dependency cannot be read or changed, retain the affected identity and explain the exact owner handoff. Coordinate required-check changes without weakening protection. Treat a display-only rename differently from a new workflow or changed trigger. The workflow_run selectors can depend on display names, reusable calls on filenames, needs on job IDs and OIDC trust on workflow identity.

Two workflows that each expose a job called Test can create ambiguous required checks. Choose unique meaningful names or preserve the existing check identity. A Kotlin Android job that fails remains failed after a rename. A skipped required matrix combination is not a passing test. Preserve coverage, dependency semantics and real job results.

## Review and verification

1. Inventory all workflows, jobs, stages, steps, matrices, names, IDs and cross-file references.
2. Map the proposed names to existing names. Preserve meaningful variants and unique check names. Identify rulesets, protected branch checks, badges, schedules, APIs, reusable callers and deployment links that refer to them.
3. Make only authorized changes. If external settings must be updated, identify their exact names and owner; do not remove protections.
4. Validate provider syntax and compare effective triggers, dependencies, matrix, permissions and artifacts against the prior configuration. Run applicable local tests.
5. Inspect the exact commit's remote CI. For GitHub with an authenticated CLI, use `gh run list --commit COMMIT_SHA` and `gh run watch RUN_ID --exit-status`. For other hosts use their actual pipeline UI or authorized CLI/API. A status badge alone is not enough. Report queued, running, skipped, cancelled, failed and successful jobs accurately. A missing job is not a pass. Record the workflow file, head SHA, event, branch, run ID and attempt when available. Compare the actual job list with the expected matrix for that event. Check for cancellation, missing runners and skipped dependencies before reporting full coverage. Check allowed-to-fail or continue-on-error behavior and actual step failures. A rerun can have multiple attempts; inspect the relevant attempt for the exact SHA and event.
6. Give the Markdown Docs skill the real workflow path, branch and observed check evidence when badge links need updating. Do not duplicate its badge policy here.

If a required Kotlin check fails, shortening its name does not fix it. Preserve the failure, investigate its logs if requested and report the actual state. If an existing repository cannot expose protection rules, leave the required name intact until the owner can verify the dependency.
