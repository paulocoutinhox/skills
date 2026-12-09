# Sources

Verified: 2026-11-05.

- [Git status](https://git-scm.com/docs/git-status): Checking the index and working tree.
- [Git diff](https://git-scm.com/docs/git-diff): Staged changes, whitespace checking, and review modes.
- [Git commit](https://git-scm.com/docs/git-commit): Commit author, messages, and amend behavior.
- [Git ignore](https://git-scm.com/docs/gitignore): Limits for tracked files and pattern meaning.
- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): No-identifier message vocabulary. Task-key messages are this collection's chosen convention.

## Professional foundation

Reviewed: 2026-11-05. Scott Chacon and Ben Straub's [Pro Git](https://git-scm.com/book/en/v2), particularly [Reset Demystified](https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified), gives the working-tree/index/commit model used by the recovery and staging procedure. The Git reference still defines exact commands.

Stored content is maintained only when the user requests a revision. There is no automatic source collector or refresh process.

## Explicit root-snapshot operations

Checked **2026-11-05** against [commit-tree](https://git-scm.com/docs/git-commit-tree),
[update-ref](https://git-scm.com/docs/git-update-ref) and [push](https://git-scm.com/docs/git-push).
Leaving out parent arguments builds a root. Expected-old local ref updates catch concurrent changes.
An explicit remote SHA lease protects that observed branch tip no matter what background fetches do.
These mechanics do not authorize history replacement, skip hooks, erase all hosted objects or
rotate exposed credentials. Real repository or user instructions decide when to use the optional
snapshot procedure. The command semantics do not prove a particular local execution or hosted rewrite.

## Remote CI inspection

Checked **2026-11-18** against the GitHub CLI manual for [gh run list](https://cli.github.com/manual/gh_run_list) and [gh run watch](https://cli.github.com/manual/gh_run_watch). The option `--commit` filters runs by commit SHA and `--exit-status` makes the watch fail when the run fails. These commands require an authenticated GitHub CLI with access to the repository.

## CI, issues and releases

Reviewed 2026-11-29. Naming length, casing, templates and release-note structure are owner preferences, not provider-imposed limits.

- [GitHub workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) and [job names](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-jobs): workflow, job ID, display name, run and matrix fields.
- [GitHub required checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks) and [ruleset troubleshooting](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/troubleshooting-rules): check names and sources are real protection dependencies.
- [GitLab CI YAML](https://docs.gitlab.com/ci/yaml/) and [CI troubleshooting](https://docs.gitlab.com/ci/debugging/): workflow names, jobs, stages, rules and validation.
- [Bitbucket step options](https://support.atlassian.com/bitbucket-cloud/docs/step-options/), [stage options](https://support.atlassian.com/bitbucket-cloud/docs/stage-options/) and [pipeline start conditions](https://support.atlassian.com/bitbucket-cloud/docs/pipeline-start-conditions/): step and stage display names, selectors and custom pipelines.
- [GitHub issue template configuration](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository) and [GitLab description templates](https://docs.gitlab.com/user/project/description_templates/): host-specific template placement and chooser behavior.
- [Bitbucket work items](https://support.atlassian.com/bitbucket-cloud/docs/create-a-work-item-in-bitbucket-cloud/): Connected Jira work item surface.
- [GitHub releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) and [generated release notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes): release and tag relationships, release.yml configuration distinct from a manual Markdown template.
- [GitLab releases](https://docs.gitlab.com/user/project/releases/) and [Bitbucket tags](https://support.atlassian.com/bitbucket-cloud/docs/repository-tags/): supported release descriptions and Git tag behavior.
- Owner examples: [FastKit issue templates](https://github.com/paulocoutinhox/fastkit/tree/main/.github/ISSUE_TEMPLATE) and [FastKit release template](https://github.com/paulocoutinhox/fastkit/blob/main/.github/RELEASE-TEMPLATE.md), including bug, feature, other and Announcements/Changes. The portable issue assets adapt their fields rather than copying project-specific Python assumptions. The release asset preserves the FastKit template exactly; copy it to the target repository's actual `.github/RELEASE-TEMPLATE.md`.

- [Git fetch](https://git-scm.com/docs/git-fetch) and [Git push](https://git-scm.com/docs/git-push): fetch and push ref semantics, explicit expected-SHA force leases. A remote-only connector needs equivalent protection.
- [Secure use of pull_request_target](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target): Privileged event boundaries and untrusted checkout risks. Verify current organization/repository event policies before selecting triggers.
- [Bitbucket Pipelines configuration](https://support.atlassian.com/bitbucket-cloud/docs/bitbucket-pipelines-configuration-reference/) and [pipeline start conditions](https://support.atlassian.com/bitbucket-cloud/docs/pipeline-start-conditions/): selectors, custom keys and step/stage configuration.
- [Azure Pipelines stages](https://learn.microsoft.com/en-us/azure/devops/pipelines/process/stages) and [stage schema](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/stages-stage): stage identity, displayName and dependency model.
- [GitHub issue form syntax](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms): Distinguish Markdown templates and YAML form schemas.

- [GitHub release management](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) and [REST release contract](https://docs.github.com/en/rest/releases/releases): existing tags, target selection, draft assets and immutable publication. Verified 2026-11-29.
- [GitLab default branch](https://docs.gitlab.com/user/project/repository/branches/default/) and [issue management](https://docs.gitlab.com/user/project/issues/managing_issues/): closing patterns and default branch behavior. Verified 2026-11-29.
- [Bitbucket Jira integration](https://support.atlassian.com/bitbucket-cloud/docs/use-jira-software-projects-in-bitbucket/): Connected work-item surface. Verified 2026-11-29.

- [GitHub CLI release creation](https://cli.github.com/manual/gh_release_create) and [release view](https://cli.github.com/manual/gh_release_view): draft creation, explicit repository selection, existing-tag verification and notes-file input. Checked 2026-11-29.

Provider examples are documentary guidance. Local repository validation does not exercise external CI, issue creation, merges, tags or releases. Validate the actual target.
