# Project inspection and evidence

Read this before you write or audit any page, a README or a page of the docs tree. Every claim of a page needs its evidence in the project at the inspected revision.

## Inventory by reader need

Inspect the actual repository tree at the target revision. Do not treat generated output, comments, issue titles or an old README as proof of current behavior. Follow local instructions before running anything.

| Claim or question | Evidence to inspect |
| --- | --- |
| Project purpose and architecture | Actual entrypoints, public API, repository description, architecture docs |
| Installation and supported versions | Manifest, lockfile where relevant, build configuration, runtime constraints, published artifact |
| CLI command or API example | Entrypoint declarations, actual help, public signatures, tests and working examples |
| Features | Implemented behavior, configuration defaults, relevant tests, user-facing docs |
| Platforms and languages | Build targets, compiler/runtime constraints, CI jobs, exact run results and device results if relevant |
| Version and publication | Real registry metadata, release tags and release state, built metadata for dynamic versions |
| License and copyright | Actual license file and package declaration; resolve discrepancies rather than guessing |
| Brand and images | Approved assets, existing logo sizes and light/dark variants, screenshots of the real product |
| CI and coverage | Actual pipeline definitions, branch/event, exact check results and coverage report scope |
| Topics and links | Canonical hosting metadata, documentation URLs, package registry, official project sites |
| Reference pages | Every public function, type, option with its default, event and error message in the code or schema, so the page lists all of them and nothing else |
| Existing docs | Every page, its links and the headings others link to, so a move or merge keeps each subject in one page and every link working |

For Python, inspect pyproject.toml and the actual package/import name, which can differ. For JavaScript, inspect package.json, exports, bin and package manager lockfile. For native projects, inspect build files, targets and documented platform toolchains. For a monorepo, check each relevant package manifest, shared build configuration and the workspace commands. For apps, verify whether a download is public, an internal distribution or a source build. Do not describe private/internal distribution as a public install.

## Classify evidence

Separate implementation state from verification state. Determine whether each material claim is implemented, configured only, planned, unsupported or unknown. Separately record whether it was tested successfully, failed, skipped, not run or verified by inspection at the stated revision. These are review states, not mandatory README labels. A failure must not disappear into 'not confirmed'; planned functionality is not the same as unsupported functionality. Record declared minimum versions independently from CI runner versions and tested versions. A successful build does not establish runtime or device behavior unless those checks actually ran. Prefer a plain description of real functionality; mention material limitations or requirements where they affect a user. A failing CI job cannot establish verified support, and a passing host build does not prove device behavior. A coverage badge does not prove correctness or security.

For a mismatch, inspect the exact revision and conflicting sources. Example: package metadata says Python >=3.12 but CI runs only 3.13. Document the declared minimum and tested versions separately when the distinction matters. Do not reduce the minimum to the matrix or expand tested coverage without evidence. If a package README is published at an older revision, distinguish that version from the current repository.

For an existing README, map claims to evidence and decide keep, correct, remove or move to a guide. For a package or tagged documentation surface, identify the exact released artifact/version; the latest checkout cannot establish what that artifact contains. When manifests, docs and behavior disagree, identify the controlling evidence for the audience and flag underlying product defects without silently changing them. Keep a concise private review ledger with section, claim, evidence, status and proposed change if the task is substantial. Do not ship that ledger in the public README unless requested. Preserve existing owner preferences, stable links and licensing; identify factual inconsistencies rather than silently choosing a conflicting contract.

If the user asks for a new README in an empty project, document only the known purpose and existing artifacts. Mark an explicitly requested planning draft as a draft. If the project is inaccessible, obtain the minimum missing facts or deliver the verified portion with the limitation in the response, not an invented repository inspection.
