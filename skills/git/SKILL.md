---
name: git
description: Manage and review Git state, branches, commits, remote synchronization and authorized delivery. Use for repository hosting setup, CI/CD workflow and job naming, required checks, issue and PR/MR templates, tags, releases, and explicit single-root history operations.
license: MIT
---

# Git

Produce a reviewed repository snapshot and carry out only the authorized delivery mode. A correct commit holds the intended change, uses the correct identity and task context, passes the relevant checks, and keeps unrelated user work.

## Scope and related skills

| Related skill | Responsibility and handoff |
| --- | --- |
| [`markdown-docs`](https://github.com/paulocoutinhox/skills/blob/main/skills/markdown-docs/SKILL.md) | README and docs structure, flat badges and topics. Supply actual CI path, branch, check status and release state; receive the badge/link changes. |
| [`git-ignore`](https://github.com/paulocoutinhox/skills/blob/main/skills/git-ignore/SKILL.md) / [`editor-config`](https://github.com/paulocoutinhox/skills/blob/main/skills/editor-config/SKILL.md) | Ignore patterns and editor rules. Supply the actual tree and tracked/generated distinctions; receive reviewed configuration paths. |
| [`code-developer`](https://github.com/paulocoutinhox/skills/blob/main/skills/code-developer/SKILL.md) / [`code-review`](https://github.com/paulocoutinhox/skills/blob/main/skills/code-review/SKILL.md) | Source implementation and behavioral review. Supply intended diff and affected contracts; receive actual test evidence. |
| [`cloud-batch`](https://github.com/paulocoutinhox/skills/blob/main/skills/cloud-batch/SKILL.md) | Runner and cloud selection, cost, execution batches and cleanup. Supply targets, commands and CI constraints; receive run/artifact evidence. |
| [`npm-library`](https://github.com/paulocoutinhox/skills/blob/main/skills/npm-library/SKILL.md) / [`pypi-library`](https://github.com/paulocoutinhox/skills/blob/main/skills/pypi-library/SKILL.md) | Package-specific metadata, artifact validation and registry trust/publication. Supply intended commit, tag and release scope; receive verified versions, artifacts and publish state. |
| [`security-audit`](https://github.com/paulocoutinhox/skills/blob/main/skills/security-audit/SKILL.md) | Broader vulnerability or credential-exposure investigation. Supply affected scope without secret values; receive authorized remediation findings. |

Select a related skill only for an additional capability in scope. Prefer its verified local entrypoint; the public link identifies the package, not a mandatory network dependency. Do not install or claim to load it automatically. If unavailable, complete independent work using native tools and primary documentation. Report missing capabilities that affect delivery. Do not delegate a step back to its existing owner.

Select the mode: read-only review, local commit, normal remote delivery, PR/MR workflow, CI setup/review, issue/template preparation, tag/release preparation or an explicitly authorized root replacement. One mode does not authorize another. A review alone does not authorize writes. Honor applicable standing repository authorization without asking again. Read [the Git workflow reference](references/workflow.md) for remote synchronization, PR/MR delivery and recovery details.

## Understand the three states

In a local checkout, the working tree contains current files, the index contains the proposed next snapshot, and HEAD normally identifies the checked-out commit through a branch reference or directly in detached state. An unborn branch has no commit yet. These states can differ. A normal commit records the index, so an edit after staging may not enter the commit. For remote-only tools, follow the workflow reference's remote procedure rather than inventing a local index.

For local work, check `git status --short --branch`, unstaged `git diff`, staged `git diff --cached`, and untracked filenames before acting. Use `git rev-parse --show-toplevel` when you are not sure which repository you are in. Never assume the open editor file, current branch name, or last shown diff defines the whole scope.

Read repository instructions and the user's intended deliverable. Find existing changes, already staged changes, merge or rebase state, and the configured author. Do not reset, clean, stash, switch branches, or amend just to make the working tree easier to handle.

Respect a stated main-only or no-pull-request workflow. In that case, work on the authorized main
branch and deliver through the authorized local or remote mode without creating a feature branch, PR, merge
commit, or dependency-update bot. Main-only does not imply history rewrite. The branch examples below apply only where branch creation is part
of the target repository's requested workflow. They do not override local instructions.

## Task-aware naming

Use an issue or task ID that was already given. Ask once only when a required ID is genuinely unknown; otherwise use the no-ID convention. Keep its exact case. Keep the rest lowercase, short and imperative.

| Context | Branch example | Commit example |
| --- | --- | --- |
| Task key | `UBKMI-1234-fix-player` | `UBKMI-1234 fix player` |
| Numeric issue | `123-fix-player` | `123 fix player` |
| No task key | `fix-player-stop` | `fix: stop player correctly` |
| New capability | `feat-book-export` | `feat: add book export` |

Choose the conventional type for the real final result, including `feat`, `fix`, `docs`, `build`, `ci`, `refactor`, `perf`, or `test`. Do not put tool names, research sources, generated attribution, or co-author trailers in commits. Use the repository's authorized identity. In a local checkout inspect the configured author; with a remote connector verify the returned commit identity. Do not impersonate another person or invent an identity.

## Build and inspect the intended snapshot

Review changed filenames before you open contents that may be sensitive. Sort source, documentation, configuration, generated output and private material. Look for environment files, logs, signing keys, credentials, runtime databases, screenshots with personal information and package or build archives. Do not print secret values during review.

Stage explicit paths. Use partial staging only when unrelated changes share a file and the chosen hunks form a complete, consistent result. Read the staged diff again after every real edit. The command `git diff --cached --check` finds whitespace errors, not missing functionality or private data.

Run the checks that fit the staged behavior. If tests use unstaged changes, the checkout that passed may differ from the proposed commit. Fix that mismatch through careful staging or a check on an isolated snapshot. Do not claim the committed content was tested just because some version of the working tree passed.

Before committing, check staged names, content, deletions, file modes, submodule references and lockfiles. An unexpected executable bit or a deleted shared configuration can matter a lot even when the source code is correct.

## Common decisions

If a temporary build file was staged accidentally, `git restore --staged -- path` removes it from the proposed snapshot and keeps the working file. Confirm the path and check the new index state. Do not use a hard reset for an index-only correction.

Ignore patterns alone do not remove already tracked files. Use the workflow reference for authorized untracking; git-ignore owns pattern design. Exposed credentials need rotation and incident handling, not merely removal from the next commit.

If there is a merge conflict, understand both intended behaviors and the common base. Resolve the contract instead of picking “ours” or “theirs” for everything. Check for leftover markers, removed validation, repeated sections and changed tests. Validate the combined result, including callers outside the conflict hunk.

If another operation changes the branch or index while you prepare, stop making changes and read the state again. Do not overwrite another process's index lock, or delete a lock without knowing who owns it. Separate worktrees help with truly independent work. They are not a reason to lose the user's current changes.

## Commit and recovery

Create one short commit per delivery. Check the new commit and the remaining working tree. A failed hook or failed commit is a failure to look into, not permission to skip safeguards. An amend needs ownership and authorization, especially when you are not sure whether the commit was published.

For a local mistake, first find out whether the fix concerns the working tree, index, commit, or branch reference. Keep content you can recover and use the smallest fitting operation. Reflog can help find earlier references, but it does not justify careless destructive commands.

A local commit alone does not authorize push, tag, release, force push or rewriting published history. An authorized remote delivery may include commit and push together. Report the hash, subject, relevant checks and whether changes remain. Do not state that GitHub CI passed when only local checks ran.

## Explicit single-root history and repository cleanup

Distinguish one new commit for a normal delivery from an explicit request to replace branch ancestry
with one parentless snapshot. The second needs rewrite authorization that applies, and remote
publication needs its real named scope. Keep the complete source and owner changes, check
incoming remote state, update refs with expected-old checks and publish only with an explicit SHA
lease when authorized. Do not remove `.git` or treat rewriting as credential erasure.

Follow [the single-snapshot procedure](references/single-snapshot.md) only for that requested mode.
It covers a reviewed index, amending an existing root versus building a new root, hook boundaries,
concurrent changes, publication and recovery and exact remote CI verification. Follow main-only
rules and keep existing authorization without inventing a branch, a PR or an extra confirmation
step.

## CI workflow and job naming

Inspect the actual provider and workflow graph, including check identities, triggers, matrix, runner targets, dependencies, artifacts, permissions and hosted settings. Use one short English word for workflow and ordinary job display names whenever possible, two when needed and three only exceptionally. Compact matrix qualifiers must preserve necessary distinctions. Keep filenames and identifiers lowercase kebab-case when the provider permits it. Display names describe purpose (Build, Test, Validate, Release) or component (Python, CXX, Generator). Preserve unique check names and meaningful matrix axes.

| Long label | Short label |
| --- | --- |
| Python compiler | Python |
| Python wheel and source distribution | Package |
| C11 and C++20 support primitives | Primitives |
| Generated Kotlin bindings on Android | Kotlin (Android) |
| Generated WebAssembly bindings in Node and Chromium | WASM (Node, Chromium), if both run in one job |
| Generated Dart bindings on ubuntu-latest | Dart (Linux) |
| Generated Dart bindings on macos-latest | Dart (macOS) |

Do not merge separate jobs or suppress failures to achieve short names. Check actual required status names, filename consumers and registry trust bindings before changing them. Follow [CI naming and configuration](references/ci.md) for provider syntax, design, security and safe rename procedure. The Git skill owns CI execution configuration and results; the Markdown Docs skill owns how badges present it.

## Issues, pull requests and releases

For repository issue templates, use the owner's default types: Bug report, Feature request and Other. Preserve useful domain-specific categories. Request actionable, redacted evidence, not credentials or irrelevant fields. Use the [bug report](assets/ISSUE_TEMPLATE/bug-report.md), [feature request](assets/ISSUE_TEMPLATE/feature-request.md) and [other issue](assets/ISSUE_TEMPLATE/other.md) as adaptable templates. For a requested GitHub issue/release template setup, create the actual destination files using the mapping in the issues and releases reference. Preparing templates means creating the files, not merely describing them. Do not add templates during an unrelated commit-only task. Follow [issues and releases](references/issues-and-releases.md) for placement, tracker workflows, PR/MR preparation and release verification.

Use the owner-style [release notes template](assets/RELEASE-TEMPLATE.md) with Announcements and Changes. Keep both template headings; actual notes may omit an empty Announcements section. Base the content on the actual release range and intended commit. Tag, hosting release, package registry publication and deployment are separate operations, each with its actual authorization and verification. No release or real issue is necessary to demonstrate a template. For registry-specific releases, use the appropriate library skill rather than repeating its publishing procedure.

## Foundations and delivery

Use the [Git reference](https://git-scm.com/docs) and [Pro Git](https://git-scm.com/book/en/v2) for command and state models. Keep the actual project policy above optional defaults. Review scope, current state, staged snapshot, tests, remote evidence and remaining changes before reporting success. Report the real hash and state, not an inferred passing badge.

See [sources](references/sources.md) and [license](LICENSE.md).
