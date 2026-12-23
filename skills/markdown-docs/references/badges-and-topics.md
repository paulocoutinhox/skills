# Badges, topics and status evidence

Read this when you choose the badges and repository topics of a README.

## Flat badge policy

Keep a single visual style: Shields.io style=flat or the host's native flat equivalent. Explicitly set style=flat where the provider supports it. Use descriptive alt text, a short consistent label and a click target that explains the status. In HTML, encode query separators as &amp;. In Markdown URLs, use normal query separators. URL-encode actual branch names, paths and labels when needed. These are example URLs with placeholders, not ready-to-publish badge links.

| Provider | Example image URL | Link target |
| --- | --- | --- |
| GitHub Actions via Shields | `https://img.shields.io/github/actions/workflow/status/OWNER/REPO/test.yml?branch=main&style=flat&label=test` | `https://github.com/OWNER/REPO/actions/workflows/test.yml` |
| GitHub native | `https://github.com/OWNER/REPO/actions/workflows/test.yml/badge.svg?branch=main` | Same workflow page |
| GitLab native | `https://gitlab.com/GROUP/REPO/badges/main/pipeline.svg?style=flat` | `https://gitlab.com/GROUP/REPO/-/pipelines` |
| GitLab coverage, when configured | `https://gitlab.com/GROUP/REPO/badges/main/coverage.svg?job=test&style=flat` | Relevant pipeline or coverage report |
| Static verified license | `https://img.shields.io/badge/license-MIT-blue?style=flat` | Actual license file |

For Bitbucket Cloud, use a real supported CI badge from the configured provider if available and permitted, linking to the actual Pipelines/build page. Bitbucket commit build statuses are not themselves a verified public SVG badge endpoint. Do not invent one or send credentials in a badge URL. For Jenkins, Azure Pipelines or other providers, take the badge URL and branch from the configured project's own documentation/UI, check visibility, use its supported flat style where possible, or omit it. Do not proxy confidential build status through a third party.

Place the centered badge row below the project subtitle, following the [header layout](readme-layout.md). Order badges by usefulness: build/test/validate first, then license, relevant runtime or package metadata, then optional release/coverage. Keep the labels short and consistent. Use one badge per distinct workflow or pipeline when it matters. A single aggregate badge is normally enough for a matrix when all jobs belong to one workflow. If provider-supported job or coverage statuses matter, present their real scope rather than inventing per-job GitHub workflow badge URLs. GitHub Actions workflow status badges report workflow status, not a chosen job. A job list can clarify supported targets but is not a badge generator. For a multi-workflow repository, select and label each meaningful workflow independently (for example build, test, generator, cxx). Do not combine unrelated checks into a static summary or create redundant badges for every step. Do not show a fake passing badge, stale screenshot, job-specific claim without evidence, or a badge that implies deployment is successful when it only represents tests.

Check workflow filename, branch, optional event filter, live status and click target. Without `branch`, GitHub's native badge shows the default branch, or the latest run of any branch when the default branch has none, so name the branch. A branch plus event=push filter can communicate push status where intended; do not imply it represents manual or other events. A live badge is a moving summary, not proof for a reviewed commit. When the intent is the latest main-branch push, specify both branch=main and event=push where supported; omit the event filter only when other workflow triggers are intended to count. Compare to the latest relevant run and note caching or missing runs. Do not rename workflows or modify triggers just to make a badge attractive. A required check rename belongs to an authorized CI change. External badge availability can depend on host visibility, rate limits and network access.

## Real badge markup and troubleshooting

An HTML row for a public repository with a real test.yml and MIT license (replace OWNER/REPO and the branch/filename with verified values):

```html
<p align="center">
  <a href="https://github.com/OWNER/REPO/actions/workflows/test.yml"><img src="https://img.shields.io/github/actions/workflow/status/OWNER/REPO/test.yml?branch=main&amp;style=flat&amp;label=test" alt="Test workflow"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat" alt="License: MIT"></a>
</p>
```

For an ordinary Markdown renderer, use linked image syntax rather than relying on HTML alignment. Verify that the source returns an image, not a sign-in page, rate-limit error, unknown repository or badge error. Inspect the badge text and the actual workflow page. If no run exists for the chosen branch, do not invent a status. If the live badge is cached or temporarily unavailable, retain a valid dynamic target or use the provider's supported native badge; disclose the observed issue. Do not replace it with a green static image. A passing workflow may include skipped or allowed-to-fail jobs; review the real results before making platform or coverage claims.

For release or registry badges, first establish the exact project identity and public distribution. Shields.io examples for real published packages are npm/v/PACKAGE and pypi/v/PACKAGE under img.shields.io, with style=flat; encode package names where needed and link to their actual registry pages. The badge's latest version can differ from the checked-out branch. Do not pin a fake number or add an unpublished package badge. Coverage needs a real reporting service, scope and branch; distinguish test coverage from supported-platform coverage. A license badge uses the exact license, not an assumption from repository visibility.

## Badge selection

Prefer CI and license badges when real, useful and safe to expose; omit them if the renderer cannot display them, their status is private, or no accurate source is available. Keep the actual license link even when its badge is omitted. Package version belongs only when the exact registry package is published and its link is useful. Coverage belongs only for an actual configured report with the right scope and branch. Runtime and supported platform badges should distinguish declared support from tested targets; choose only the ones useful to the intended audience. Release badges require actual releases. Downloads, stars, forks and other vanity counters are optional, not defaults. Avoid duplicates and keep factual static badges separate from live status badges.

## Repository topics

Read the actual hosted topics and compare them with the project's capabilities and discoverability goals. Prefer relevant terms for the purpose, ecosystem, language/framework and audience. Use lowercase hyphenated terms where the host requires or supports them. GitHub currently allows lowercase letters, digits and hyphens, at most 50 characters per topic and 20 topics per repository. Check current limits; do not apply GitHub constraints to other hosts automatically. A collection might use agent-skills, codex and developer-tools. A Python HTTP library might use python, http-client and async. Do not add unrelated popular terms or every dependency. Do not confuse topics with issue labels, CI runner tags, or version tags.

For a review, first record existing topics, propose additions and removals with reasons, and preserve intentional project-specific ones. For example, a multi-language native binding generator might need code-generation, interop and its primary target ecosystems rather than every transitive library. Keep repository About text aligned with the same factual one-sentence value proposition when its edit is requested. If authorized and supported, apply only the reviewed topic list and verify the saved metadata. Do not drop intentional existing topics without reason. If the host or connector cannot edit topics, provide the exact proposed set and settings location. GitHub's replace-topics operation replaces the entire list, so preserve reviewed existing values and re-read metadata after an authorized change. Never apply a topic list to another repository or expose confidential details. A README edit never authorizes a release or creates a Git tag.
