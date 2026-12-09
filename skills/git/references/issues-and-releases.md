# Issue templates and releases

## Issue templates

The default owner convention is the three categories used by FastKit: bug report, feature request and other. Use clear English names and lowercase kebab-case filenames. Copy and adapt the bundled assets; do not introduce placeholder labels or assignees that the tracker does not actually have. Preserve domain-specific templates that are genuinely useful. Keep descriptions short and ask only for evidence needed to act.

- Bug: actual and expected behavior, minimal steps or reproducer, version/commit, OS/toolchain as relevant, redacted logs/screenshots and extra context.
- Feature: the problem, proposed result, alternatives, acceptance criteria or a concrete usage example.
- Other: a clear question or task, relevant context and desired outcome. Avoid an empty form if that makes the issue unusable.

Do not request passwords, API tokens, private customer records or full environment dumps. Use an existing private security reporting path for vulnerabilities; if absent, identify that gap without inventing an email address. Search existing issues before creating an actual report, use a concise title and verified labels, reference real related issues, and record concrete reproduction and acceptance evidence. Do not create, close, assign or label actual issues unless in scope.

### Provider placement

For GitHub, use the following explicit mapping from the installed skill directory to the target repository root. Copy the files when template setup is requested, not for an unrelated Git operation. An issue-only setup need not modify release configuration, and a release-only setup need not change issue templates.

| Bundled file | Target file |
| --- | --- |
| [Bug report](../assets/ISSUE_TEMPLATE/bug-report.md) | `.github/ISSUE_TEMPLATE/bug-report.md` |
| [Feature request](../assets/ISSUE_TEMPLATE/feature-request.md) | `.github/ISSUE_TEMPLATE/feature-request.md` |
| [Other](../assets/ISSUE_TEMPLATE/other.md) | `.github/ISSUE_TEMPLATE/other.md` |
| [Release template](../assets/RELEASE-TEMPLATE.md) | `.github/RELEASE-TEMPLATE.md` |

Adapt the issue bodies to the project. Keep the release template exactly in the owner's FastKit format unless the target project requires a different layout. Inspect existing templates before replacing any: do not leave duplicate Markdown/YAML templates for the same category. Retain distinct project-specific templates only when useful and consistent with the user's requested taxonomy. Verify that the actual destination files exist on the intended branch. A setup task is not complete if the files exist only inside the skill.

| Host | Location and behavior |
| --- | --- |
| GitHub | .github/ISSUE_TEMPLATE/bug-report.md, feature-request.md, other.md with YAML frontmatter name/about/title/labels/assignees as applicable. Markdown is the owner default; GitHub YAML issue forms are an alternative only when the target project's policy or user request calls for them. Optional config.yml controls chooser behavior and contact links. Templates must be available on the default branch for the chooser. |
| GitLab | .gitlab/issue_templates/bug-report.md, feature-request.md, other.md on the default branch. Use the Markdown body without GitHub-specific frontmatter. Inspect the project's template chooser and actual issue settings. |
| Bitbucket Cloud / Jira | Check the connected tracker and available project-level work item types, forms and permissions. Keep equivalent Markdown templates in a documented repository location if no native template mechanism is configured; do not claim .github/ISSUE_TEMPLATE automatically works there. |
| Other | Use the tracker’s documented location and schema; adapt the same content and verify selection behavior. |

Validate YAML frontmatter or issue-form schema where used, check links and labels, and inspect the real chooser if available. GitHub Markdown templates use `name` and `about` for the chooser. The title, labels and assignees fields can remain empty; configure only real values. Author guidance can use HTML comments so prompts are visible while editing but do not clutter submitted issues. Markdown templates are not forms with enforced required fields. Verify the repository has issues enabled, the templates are on the actual default branch, and the chooser shows the intended categories without duplicates. An optional config.yml may set blank issue behavior or verified contact links; do not add it or disable blank reports without a reason. Organization-wide defaults may affect the chooser. Template edits do not authorize filing test issues on a live project. Report separately whether files were prepared, published to the default branch, and verified in the chooser.

## Issue lifecycle and PR/MR templates

Inspect the actual tracker settings, labels and existing issue categories before editing. Distinguish template creation from creating an actual issue, changing labels, assignment, priority, milestones, state or closing an issue. For an authorized issue, search existing reports, verify the repository and title, add only real labels or relationships, and check the returned issue URL and state. A duplicate report can point to the existing issue instead of creating another when that serves the task. Do not close an issue on the assumption that a commit automatically fixes it.

For repositories that accept PRs/MRs, a short optional template can request summary, reason, test evidence, risk/compatibility, screenshots when relevant and linked issue. Use the real hosting convention: GitHub supports pull request templates in documented root, docs or .github locations; GitLab uses .gitlab/merge_request_templates for description templates. Bitbucket/Jira workflows vary by configuration. Do not create PR/MR templates or enforce a PR process in a main-only repository. The Git workflow reference owns actual review-branch delivery.

GitHub YAML issue forms use name, description, body and supported input types; field IDs must be valid and unique where supplied, and validations must match the input type. Markdown templates use name/about frontmatter instead. Do not mix these formats or copy GitHub frontmatter to GitLab; retain user-friendly text and an escape path for reports that do not fit. Do not auto-assign arbitrary people or enforce labels that do not exist. Confirm native template selection without filing an unsolicited live test issue.

## Release notes

Use the owner-style Announcements and Changes sections from FastKit as the default. Keep both headings in the template; omit an empty Announcements section in actual notes. The bundled release template is a Markdown authoring aid. On GitHub, place it at .github/RELEASE-TEMPLATE.md when this convention applies. GitHub does not automatically load that arbitrary file as release notes; use its contents deliberately in the release UI/CLI/API. GitHub's separate .github/release.yml config controls automatically generated release notes. Do not confuse these files.

GitLab releases have a tag and Markdown description; pass the prepared notes to the actual release UI, supported CLI or authorized CI job. Bitbucket Cloud supports Git tags; use a documented release-notes file or the project's configured Jira/artifact release process rather than pretending a GitHub release API exists. Other hosts use their documented release surface.

Separate release notes preparation from repository tag creation, hosted draft/release publication, package uploads and deployment. Version selection belongs to the actual project policy; use the registry-specific skill for package identity and trusted publication. Do not infer the latest release from the highest-looking Git tag, because prereleases and non-release tags can coexist.

For a real authorized release:

1. Identify the intended commit, release scheme and previous actual release tag (or first release). Verify the target commit, version manifests, changelog policy, tag collisions and draft/prerelease choice. Resolve the previous release to its actual tagged commit and relevant monorepo component. Compare full trees for unrelated or rewritten history. Use SemVer only when it fits the project's contract, including the project's chosen v-prefix.
2. Inspect the complete relevant diff and issue/PR references. Write user-facing notes: announcements only when there is news, changes grouped by useful categories if necessary, breaking changes and actions prominently explained, verified fixes/features, known limits and supported artifacts. Remove unused example text; do not invent issue IDs, contributors or dates.
3. Verify clean builds, tests and artifacts for the intended revision; check checksums/signatures when the project provides them. A Git tag is not a release or package publication. Do not treat a release as a deployment or automatically publish a package.
4. Prepare the notes and planned tag/assets. Publish only the explicitly authorized operations, following protected tag and release policies. Prefer local notes unless a remote draft is authorized. For GitHub immutable releases, attach reviewed assets to an authorized draft before publication. A release can create a new tag or use an existing one; target_commitish does not retarget an existing tag. Verify the actual tag commit and use an exact revision rather than a moving branch when creating a tag. If publication fails, inspect whether the tag, draft, assets or release already exist before retrying. Do not overwrite or delete published releases to repair an error without authority.
5. Verify the actual tag points to the intended commit, release state/notes and asset availability. Report exactly what was prepared, tagged, uploaded, released or not executed.

For a Git tag, inspect the exact name and target first, including local and remote tag collisions. Use `git ls-remote --tags <remote> refs/tags/<tag>` and inspect the peeled ref for annotated tags when needed; resolve a local tag with `git rev-parse <tag>^{commit}`. Annotated tags carry metadata and can be signed under the project's policy; lightweight tags are plain references. Use the project's convention, never replace an existing published tag silently, and push only the authorized tag rather than every local tag (for example `git push <remote> refs/tags/<tag>:refs/tags/<tag>`). Verify the dereferenced commit for an annotated tag. In a hosted release, distinguish draft, prerelease and published states; confirm download assets and actual notes. A published release must not be represented as a successful deployment unless separately verified.

### GitHub release preparation example

Keep the checked-in template unchanged. Prepare a separate notes file from the actual change range, replacing the example announcement and listing verified changes. Do not submit the template itself as finished release notes. If there is no announcement, omit that section in the final notes. Put breaking changes and required user actions before ordinary changes when relevant.

For an authorized draft with an already created and verified remote tag, GitHub CLI supports the following example (replace the repository, tag and notes path with reviewed values):

```bash
gh release create v1.2.0 --repo OWNER/REPO --verify-tag --draft --title v1.2.0 --notes-file /path/to/notes.md
```

This command creates a remote draft. It is not a read-only validation command. The option `--verify-tag` requires the tag to exist on the remote; verify its resolved commit separately before running it. Inspect the draft with `gh release view v1.2.0 --repo OWNER/REPO`, verify intended assets and publish only if explicitly authorized. For immutable releases, attach all intended assets before publication. If no release operation is authorized, deliver the local notes only.

Example: A repository adds a README and CI naming convention but has no requested release. Commit the templates and documentation only. Do not create a version tag, fake release notes, or package upload. If the first release is explicitly requested, use its actual version and verified contents without inventing a previous tag.
