# Paulo Skills

## Purpose and operating contract

The canonical repository is `paulocoutinhox/skills`. Use that path in repository links, badges,
clone instructions and task prompt provenance. The collection's visual brand is Paulo Skills.

This repository distributes independent descriptive Agent Skills in English for Codex, Claude Code, and other clients implementing the shared Agent Skills format. The product is researched procedural knowledge, written in `SKILL.md` with focused reading references and document templates. The current skill inventory is the README catalog. There is no collection-wide application runtime or autonomous content maintenance service.

Read this file before editing. Inspect the relevant skill entrypoints, linked resources, README and current worktree before deciding the scope of a change. Follow the user's requested outcome and existing authorization. Complete independent work when an input is missing, and identify the exact decision or external capability blocking the remaining work. Do not claim that a skill, source, command or remote operation was used unless it actually was.

Keep this file an instruction manual for the present repository. Describe what the project contains, how it is organized, what maintainers must do, and how to verify their work. Replace obsolete instructions when behavior changes. Do not add task diaries, completed-work lists, before/after narratives, migration stories, or historical implementation notes. Report delivery history through Git and the task response.

The same rule applies to every skill, reference, template, README section and `docs/` file. Describe only current formats, layouts, versions and procedures. When a skill's own output format or rules change, replace the old guidance completely. Do not add conversion or migration procedures, compatibility rules, old-format detection, fallback handling or before/after explanations, whether for an earlier form of a skill or for older versions, deprecated APIs and retired services of an external product. Direct the agent to the current supported version, API or service instead. Moving a project to a newer revision through fresh references and deliberate merges is current maintenance, not legacy support.

## Repository map

- The file `skills/<skill-name>/SKILL.md` is the portable entrypoint for one capability.
- The folder `skills/<skill-name>/references/` contains detailed guidance loaded only for the relevant task.
- The folder `skills/<skill-name>/assets/` contains templates copied into user projects.
- Skills contain no executable helpers, parsers, counters, converters, generated API catalogs, or automatic data refresh machinery.
- The file `AGENTS.md` contains all collection-wide authoring, architecture, research, organization, validation and delivery rules, regardless of the skill being edited.
- The file `README.md` is the short public entrypoint: centered logo/wordmark, centered subtitle, flat badges below the subtitle, project summary, quick install command, full uninstall command, brief invocation examples, skill catalog and links to `docs/`. The wordmark already contains the project title; do not repeat it as a separate title.
- The file `docs/installation.md` contains installation, update and removal instructions. The file `docs/usage.md` contains invocation guidance. The file `docs/development.md` contains validation and repository organization.
- The file `docs/task-prompts.md` explains how to use the ready-to-copy task prompts and indexes their groups. Each hyphenated file in `docs/prompts/` holds one group's prompts. Name every `docs/` file after what it contains, never `README.md`.
- The file `extras/images/logo.svg` is the editable vector brand asset.
- The files `extras/images/skills/<skill-name>.svg` hold each skill catalog icon as a 512 × 512 vector with a transparent background, colorful filled shapes, and no common background tile or frame. Keep the README catalog in alphabetical order by exact skill name and its count equal to the actual number of packages. Add a matching icon when adding a skill and display it in the README Image column using HTML `width="100"` and `height="100"`. Keep these decorative assets outside the portable skill packages.
- The file `extras/images/logo-dark.svg` is its dark-background variant. The file `logo-master.png` retains the generated raster concept. Keep bitmap provenance and editable vector assets distinct.
- Both vector logos use the approved `#22C7B5` teal wordmark and secondary module, with their respective indigo main module. Preserve geometry and spacing when changing palette.
- The folder `scripts/` contains repository validation utilities.
- The file `scripts/html-link-helper.py` is an internal standard-library HTML parser for the repository checker, not a standalone command or a distributed skill helper.
- The `Makefile` provides help and thin targets for the existing Python/uv contributor commands. The target `make validate` is the local/CI aggregate, and `make valide` is its alias.
- The folder `tests/` checks repository validation, configuration and packaging using temporary directories.
- The folder `.github/` contains validation CI, issue templates, a release-notes template, and funding metadata. Do not configure bots to create pull requests.

Keep general rules in this file and skill-specific procedures inside the corresponding existing
skill package. Public collection documentation lives in `docs/` and the README stays short, linking
to it. Skills never link to or depend on `docs/`, so each package still works when copied alone.
Do not create per-skill usage guides, review archives or separate general-rule files. Do not move
collection documentation into skills. Focused skill references and document/configuration assets
exist only for their actual domain task, not for repository policies, installation manuals or task
history. Keep task checklists and review results in the conversation. The README catalog links
directly to each SKILL.md.

## Capability boundaries

Select the smallest set of skills that covers the task. Compose complementary capabilities through explicit inputs and handoffs. Give each procedure one authoritative skill. Cite related skills by exact name and optionally by their canonical public repository URL instead of copying their instructions. State the trigger, relevant input, expected handoff and which skill owns the decision. Prefer the verified local skill when available; public links point directly to its SKILL.md and identify the package only. Reference another skill only when its separate capability is relevant. Reciprocal citations are allowed; circular execution is not. Related skills are optional, not runtime dependencies. Resolve their actual installed entrypoints when needed, and never claim a skill was loaded if it was not. When a related skill is unavailable, complete the independent scope and use the project's native tools and authoritative documentation for the missing capability. Do not create cross-package relative links, automatic installations, mandatory external resource dependencies, or circular delegation. A local safety boundary or a short prerequisite may be repeated when needed to prevent an unsafe or incorrect standalone operation.

| Capability | Responsibility |
| --- | --- |
| Skill Creator | Research, portable authoring, instruction quality, execution-gap diagnosis and user-requested knowledge maintenance. |
| Kanban Board | Local, unversioned single-file KANBAN.md with the board under the title, rules after the cards and the archive last, common non-blocking terms, stable card identity and placement, manual board/record consistency, done window, work state, blockers, capacity and evidence. The board changes right after every change of work and never holds sensitive data. Tracking does not authorize executing the cards. |
| Code Developer | Implementation, language/framework guidance and the code inside documentation examples. Markdown Docs owns README files, docs trees and the pattern of every Markdown page. |
| Vue App / React App | Feature/component architecture, state ownership, forms, data boundaries, lifecycle, and production verification. |
| Tailwind CSS | Tokens, semantic variants, responsive/theme behavior, class generation, and accessible presentation. |
| Queuefy / Cachefy | Python queue/cache integration, actual upstream contracts, lifecycle, concurrency, and consistency boundaries. |
| Kaktos Site / Fastkit App | Application creation with the exact upstream purpose, layout, feature contracts, and native Python commands. |
| Haylen App | Separate app screen navigation and retained UI from game simulation and plugin-native screens. Own real project/plugin generation, `haylen.json` platform customization, SDK builds, deliberate upgrades and target verification. |
| Reliable Information | Verifiable source selection, claim appraisal, citations, uncertainty, and withholding unsupported conclusions. |
| Web App Testing | Local Playwright, actual cloud-browser/CI/monitoring distinctions, supported current services, and execution evidence. |
| Code Review | Evidence-based assessment and cross-project impact analysis. Implement fixes only when requested. |
| Security Audit | Platform-specific trust boundaries, vulnerability investigation, evidence, and remediation guidance. |
| Editor Config / Git Ignore | Actual repository file conventions and generated/private file exclusions. |
| Git | Git state, branches, commits, remote delivery, hosting conventions, CI naming and orchestration, issues, PRs/MRs, and repository tags/releases. Registry-specific publication belongs to the relevant library skill; cloud runner planning belongs to Cloud Batch. Root snapshots and remote rewrites require their actual explicit scope. |
| Markdown Docs | README files and documentation trees: public README discovery, factual project summary, centered branding, flat badges and status presentation, repository topics, docs indexes, guides and reference pages, the page pattern of every Markdown file, evidence, examples, and link, table and rendering checks. Git owns CI configuration and issue and release templates. Code Developer owns the code inside examples. |
| npm Library / PyPI Library | Package design, consumer verification, CI, and trusted registry publication. Account-side trust remains explicit. |
| Book Creator | Editorial structure, typography, navigation, citations, production geometry, and print/digital deliverables. |
| Animated Shorts | True-story vertical shorts with 2D cartoon cards in a painted 3D three.js world inside Remotion: facts and beat script, word-timed shot plan, camera grammar, world light and colour, card characters, ink, lens blur and grade, synthesized sound and mix, look matching and frame QA. Remotion owns general project setup, captions and cloud rendering. |
| Motion Graphics | Narrated editorial story films in 9:16 and 16:9 built as HTML with GSAP and rendered with HyperFrames: shown and spoken script, forced word alignment, licensed real material, cut-outs, page highlights, device library, colour worlds, soft sound and measured motion targets. |
| Live Carousel | Instagram carousels of looping 4:5 video slides on one code-made song: slide grammar, beat grid, seamless loops, travelling ball, photo mode, HyperFrames render and posting folder. Social Post owns polished captions. |
| Roblox Shorts | "What if" fan shorts in a blocky game world drawn on an HTML canvas: story formula, block rig, game interface, captions, voice casting, chiptune and effects, in-browser render, fan-content and kids-audience boundaries. |
| 3D Scene Craft | Engine-agnostic craft of 3D scenes for demos, samples, tests, showcases and small games: scene brief, blockout, modeling at real scale, Blender scripts exported to glTF and validated, materials and palette, light and exposure, camera framing clear of UI, labels, legends and state changes, motion, rig sockets and morph targets, and capture-based review with verdicts. Engine skills own their APIs and build commands. |
| Social Post / Social Thumbnail | Platform-specific copy, visual design, export requirements, and content quality. |
| Remotion | Prompt-to-video planning, frame-driven React compositions, motion, media, narration/captions, reusable templates, Player, local/server rendering and authorized Lambda execution. |
| Android App Testing | QA from Windows, macOS, and Linux, actual emulator/hardware/lab coverage, and execution evidence. |
| Apple App Testing | QA from macOS across iOS/iPadOS, tvOS, macOS, visionOS, and watchOS with supported inputs and destinations. |
| Cloud Batch | Where and how builds and tests run: free CI as the main gate, rented machines as self-hosted runners when hosted queues hold gates back, own machines, Xcode Cloud, AWS, Azure, Google Cloud, Scaleway cloud Macs, NoMac virtual Macs, Device Farm and Google Device Run, shared batches from bundles, honest step results, caches, conventional credentials, budget and quotas, self-destruct timers, proven cleanup and an optional emoji status tracker updated after every change of state. The testing skills own test-case design. |
| App Store Connect / Google Play | Supported API-family and field ownership, build/sign/upload, ASO, media, pricing/availability, billing, policy readiness, review correction and release controls with exact evidence and console handoffs. |
| RevenueCat | Products, entitlements, offerings, packages, paywalls, SDK integration, and subscription operations. |
| Pushover | Push notifications through the Pushover API: keys from the environment, message fields and priorities, immediate sends, one-time and recurring schedules in the operating system or the agent client, receipts, and listing, changing and cancelling. Queuefy owns durable job queues inside a Python application. |
| Playgama | HTML5 packaging, Bridge lifecycle, supported tools, monetization/media, numbered moderation requirements, engine/destination scope, regression evidence and publication stages. |

Domain-specific limits and platform support belong in the responsible skill and its source notes. Describe actual simulator/device and cloud coverage, API/CLI availability, account/legal prerequisites, and lifecycle states. Testing is distinct from store release. Subscription infrastructure does not replace store app records, binaries, review, or initial account setup. Keep private uploads, paid runs, account mutations, and publication within the user's actual authorization.

For Haylen, derive application guidance from current `samples/apps`, the upstream navigation guide
and actual game samples. App pages are `ui.Screen` classes in the engine's navigation stacks, tabs,
splits and presentations inside one frame GUI, with typed routes, navigation-owned back and explicit
state ownership. Scenes hold whole flows and games, and an app is not a simulated game world. Treat
native SDK screens as plugin foreground flows, not ordinary page navigation. Explain that `haylen.json`
`platforms` keys and named `files` customize generated, disposable projects under `build/apps/`, and
that the app holds no platform project. Upgrade projects/plugins to a later engine revision
through reference comparisons and deliberate merges, preserving intentional customization. Never
invent an upgrade command or call a last-build `app verify` result runtime QA.

## Portable package structure

Use the shared Agent Skills specification. Every skill directory must contain `SKILL.md` with YAML frontmatter containing `name` and `description`. The name matches the directory, uses lowercase ASCII letters, digits, and single hyphens, and is at most 64 characters. The description states the capability and activation conditions, is nonempty, and is at most 1,024 characters. Use only standard frontmatter for portable entrypoints. Optional standard fields must satisfy the specification. Client-specific metadata is optional and must never be required for the workflow.

Keep the principal professional procedure, decisions, worked examples and quality criteria in the entrypoint. Put provider details and reusable examples in focused references; do not repeat full tables or procedures in both places. Keep it below 500 lines and preferably below 5,000 tokens. These are project limits and specification recommendations, not additional mandatory format fields. Link focused references and document templates with a clear purpose. Do not create empty directories or unfinished implementation scaffolds. A skill must work when copied independently. Never link outside its directory for required guidance.

Use relative links inside the package for required references and assets. Every supporting resource must be reachable from the entrypoint through relevant guidance. Assets are usable document or configuration templates. Keep licenses, examples, metadata, and resource names consistent with the actual package. Remove obsolete resources and their callers together.

Resolve each Markdown link relative to its containing document. A sibling reference uses its filename,
and an asset linked from a reference uses `../assets/`. Do not prepend `references/` again inside that
directory. This file-relative rule and the independent-package boundary apply together.

## Research and professional instruction quality

Research before creating or materially updating a skill. Prefer current official specifications, vendor/API documentation, language references, and authoritative standards. Use relevant professional books, research, and engineering material to substantiate judgment when they add practical value. Do not present a popularity list or bibliography as a substitute for explaining the procedure. Never imply that an inaccessible standard or unread book was consulted in full.

Record source links, actual verification dates, applicable versions/platforms, and consequential claims in focused source notes. Explain conflicts instead of silently combining incompatible requirements. Separate official requirements, user/project conventions, and recommendations. Identify configurable defaults and when they should change. Do not copy entire standards, manuals, prompts, or third-party source files.

Write instructions an agent can act on. Explain:

- Scope, triggers, exclusions, required inputs, sensible defaults, and decisions that require clarification.
- Prerequisites, supported environments, real tools, authentication boundaries, and authorized operations.
- Ordered steps, intermediate artifacts/states, decision criteria, and relevant alternatives with their selection conditions.
- Concrete examples with realistic inputs and outputs, including at least one meaningful failure or boundary case.
- Actual error handling, partial completion, recovery, unsupported operations, and exact human or console handoffs.
- Deliverable formats, acceptance criteria, inspection procedures, and evidence needed to claim completion.

Cover the supported cases with appropriate depth. Route conditional language, platform, production, or service details into focused references without making the main workflow superficial. Do not claim exhaustive support for cases that have not been researched. Recheck volatile platform limits, registry contracts, tool versions, and production templates for the actual operational task. Keep that verification distinct from authorization to update this repository's stored facts.

## Mandatory descriptive-content rules

Never mark a skill, reference or source note as not tested, not confirmed, unverified, not rendered or unreadable. Do not write that nothing was run while the skill was written, that a page could not be opened, that only part of a source was read, or that a fact came "from practice" or "from the docs only". Research as far as the reachable sources go and write the result as current guidance. Leave out what you could not establish, or turn a fact that must be checked at work time into a concrete check step for the agent. Report what was really checked in the task response, not in the skill. Instructions that tell the agent to report the checks that did not run in its own task remain normal procedure.

When a skill is built from or improved over someone else's repository, video, channel or project, never name that original repository, author, channel or work in the skill, its source notes, license, README row, docs or prompts. Rewrite the technique in original words and bundle none of its code, fonts, media or text.

Write the researched procedure, decisions, actual limits, examples, quality criteria, and explanations in each `SKILL.md`. A skill must teach the agent how to perform the work professionally. Do not replace that knowledge with scripts, parsers, generated data files, large schema dumps, or a request to research everything later. Focused language references and bibliographic source notes can support the entrypoint, but must not leave its principal workflow unexplained.

Only the user initiates content maintenance through a request in this repository. Research and edit the affected instructions when requested. Do not add scheduled refreshes, web scrapers, background updates, self-updating scripts, automatic synchronization, or CI jobs that change skill facts. Verification dates describe what was actually checked, not a promise that data remains current. Operational consultation of a vendor's API contract does not authorize rewriting this collection's content.

Skills that produce finished user-facing content, such as books, posts, thumbnails, videos, paywalls, game metadata and store copy, must require that content to read as natural content. It never narrates how it was produced and never mentions AI, agents, tools or prompts unless the user asks. A platform-required AI or synthetic-media disclosure goes to that platform's own setting or declaration, not into the content.

Social publishing and thumbnail skills are descriptive. Explain text limits, visual decisions, export settings and checks in prose. Use native publishing/editor tools where available. Do not bundle character counters, image converters, regex datasets or similar automation. Other skills follow the same knowledge-first rule.

The repository's static-validation commands are contributor tooling, separate from skill content. They must not refresh provider information or perform user-domain tasks. If the user explicitly requests an automation script, write it in Python and run it with uv. Do not introduce Bash or JavaScript wrappers. Native application code can use its required language, and direct vendor CLI commands remain appropriate examples. Explain this distinction rather than turning frontend implementation or a Git command into an artificial Python wrapper.

Do not invent APIs, copy private credentials, flatten lifecycle states, or represent unsupported console steps as available API operations. Release and build guidance reuses
the owner's existing approved signing setup. A routine build or upload never authorizes creating a
keychain, keystore, or replacement signing credential. Require a separate, explicit request for a new
signing setup. Document supported resource groups, request semantics, authentication, ordered state transitions and exact human handoffs in the skill text.

For store/API skills, distinguish create/update/response models, edit-scoped versus standalone writes,
repeated-field replacement, current resources and state-dependent permissions. Name a deprecated
resource only to tell the agent not to use it, without a compatibility procedure.
Document consequential defaults, commercial/customer effects and verification of saved fields.
Keep the readable workflow and examples in Markdown. Do not substitute a generated contract dump.
ASO guidance explains intent and truthful relevant wording. Meaningful near-capacity title/subtitle
or short-description use is an owner preference, not a store minimum or ranking guarantee.

## Creating and updating skills

1. Inspect the current package boundaries and related documentation. Identify the requested outcome, realistic users/tasks, inputs, exclusions, and authorization boundaries. Resolve whether the work belongs in an existing skill or a distinct capability.
2. Research the consequential details before drafting. Establish supported cases, official requirements, configurable defaults, professional recommendations, and a source record.
3. For a new skill, choose a narrow hyphenated name and a discriminating activation description. For an update, inspect the complete affected procedure and its references so edits do not leave contradictions elsewhere.
4. Write the actionable entrypoint with the principal workflow, decisions, examples, errors, and quality checks. Explain the actual native tools and supported operations. Extract substantial conditional details into focused references.
5. Add only resources that materially support the written procedure. Keep the package independently installable, resources reachable, and terminology consistent. Do not bundle executable helpers or generated API data.
6. Update the README catalog and links, the affected `docs/` guides and task prompts, plus any general instructions in this file affected by the change. Keep the skill's procedure self-contained instead of creating a separate usage guide. Remove superseded guidance and unused resources in the same scope.
7. Run official `skills-ref` validation and relevant repository checks. Inspect local links and standalone package boundaries. Verify the Skills CLI flow when package layout or distribution instructions change.
8. Review realistic success, missing-input, conflicting/default, unsupported-operation, authorization, and failure scenarios. Check that an agent can identify the next action and expected result from the instructions. Format validation does not establish domain correctness.
9. Inspect the final diff for consistency, researched claims, current documentation, unintended changes, and private/generated artifacts. Report actual verification and unresolved limits. Follow the Git delivery rules when committing.

Do not broaden authorization, auto-publish content, or install into user directories merely because a skill is being authored. A source URL, prompt example, or documented command is not evidence that an operation executed.

## Task prompts and group coverage

Maintain the [task prompts](docs/task-prompts.md) as practical, copyable examples. Every skill must appear in the README catalog and in at least one usable prompt. Every new task group needs a dedicated prompt, placed in the matching group file or a new hyphenated group file listed in the prompts index. When adding, removing, renaming or materially changing a skill or group, update the affected catalog links and prompt examples in the same change. Keep prompt-maintenance rules here and public examples in `docs/prompts/`.

Prompts must identify `paulocoutinhox/skills` as the intended source, name the applicable skills, and direct the agent to read their actual `SKILL.md` files and relevant references. Provide an explicit root/path input and handle missing or same-name packages honestly. Naming a GitHub owner does not install or activate skills. Do not invent a universal command namespace or promise that prompts override client permissions or higher-priority instructions.

Keep prompts ready to copy with clearly marked inputs, a concrete task, observable deliverables, appropriate checks and relevant authorization boundaries. Explain client-specific selection separately from portable file-reading instructions. Choose the smallest applicable skill set. Combined tasks must define stage order and handoffs rather than loading unrelated skills. Keep factual procedures in the skills and link their entrypoints instead of duplicating volatile limits in prompt examples. Confirm official client invocation behavior when changing that guidance.

## Code and content conventions

Write instructions, code, identifiers, comments, commit messages, and documentation in English. Use plain, easy English with short sentences and the common, everyday term for each thing, in every skill, reference, template, README section and `docs/` file. Avoid jargon, rare words and invented labels when a common word works. Keep a precise technical term only when it is the name people actually use, such as an API field, a command or a standard, and explain it in plain words when a reader may not know it. Use hyphens for filenames unless a language or tool requires another form, such as Python imports, `SKILL.md`, `AGENTS.md`, or GitHub's template filenames. Give each class, enum, component, view, or page its own appropriately named source file. Do not hide a second class/enum in a file by calling it supporting code. Language-required constructs keep their valid structure. Keep responsibilities visually separated with blank lines. Prefer readable concrete code, explicit errors, early returns, and named intermediate results. Avoid compatibility layers, generic fallbacks, dead code, speculative abstractions, and duplicated processes. Extract a context-specific helper class only when shared support logic warrants it, in its own file.

Every sentence, comment, heading, title, name, label, list item and descriptive table cell starts with a capital letter, in skills, references, templates, examples and repository docs. When the natural first word is code or another lowercase term, put a describing word before it, as in "The `publish` command…", and never change the term's own spelling. Comments are rare, explain necessary intent, use complete English sentences, and end with a period. Do not join prose sentences with semicolons or add decorative section comments. Required syntax, shebangs, formatter directives, and declarative configuration headings are exceptions to prose rules. Python `__init__.py` files remain completely empty. Do not use `TYPE_CHECKING` imports. Use uv for dependencies and Ruff for Python formatting and linting.

Keep each function call with its complete argument list, each signature and each string literal on one line, in repository tooling and in every skill code example. Name long argument expressions instead of wrapping arguments under an opening parenthesis. The repository's Ruff configuration uses a wide `line-length` with the magic trailing comma disabled so the formatter joins calls. Skills that configure a formatter must teach the same width policy, and the Code Developer profiles hold each language's exact setting.

Every Python filename under `scripts/` uses hyphens between words, including internal helper
modules. Load a hyphenated sibling module with standard-library `importlib.import_module` using
its exact stem. Do not retain underscore aliases or duplicate module files. Test filenames and
imports under `tests/` retain Python's normal unittest discovery conventions.

Preserve the requested development preferences in the code-developer references. Distinguish them from universal language rules. Do not claim that a slug replaces authorization, a print PNG replaces a required press PDF, an Arial choice is mandated by ABNT, or one spine multiplier fits every paper and binding.

## Commands and verification

Distribute skills through the Vercel Skills CLI. The guide `docs/installation.md` runs the latest CLI with
`npx skills`, without a version pin, and provides single-command examples for both installation
scopes, collection-wide and selected updates and source-scoped removal. The README quick install and uninstall
commands use the same unpinned form. Because the latest CLI can change install paths or options,
recheck the documented paths and flags against the current CLI release when editing installation
guidance.
When changing distribution, test the published CLI in a temporary project. Verify that the selected
clients can find the complete skill directories, the CLI records their source and removal by source
preserves unrelated skills. Preserve existing user installations during repository work.

Use Python 3.11+ and uv for contributor tooling. The locked environment supplies skills-ref,
Ruff, EditorConfig and the CommonMark parser.

The checker validates self-contained skill packages and real repository Markdown links. A skill
must not depend on a collection-level usage guide. Exercise contributor tools using isolated
temporary fixtures, including actual subprocess invocation from another working directory when
module loading or CLI behavior changes. These checks do not execute every described domain task,
verify remote URL availability or certify a model's compliance with the written instructions.

```bash
uv sync --locked
uv run --locked python scripts/validate-skills.py
uv run --locked python scripts/check-repository.py
uv run --locked python -m unittest discover -s tests -v
uv run --locked ruff check .
uv run --locked ruff format --check .
```

The files `pyproject.toml` and `uv.lock` pin the validation environment. The `skills-ref` upstream revision is immutable. Local validation and CI use `make validate`, whose skill-format step calls `scripts/validate-skills.py` and invokes `skills-ref validate` for every immediate skill directory, stopping on failure. CI runs on pushes to main and manual dispatch, with read-only repository permissions and no model calls or model credentials. Network is required to install tools, not to validate installed skills. The Makefile contains direct tool invocations, not domain automation or a separate validation implementation.

Run only checks warranted by the change. Documentation changes need local-link/integrity checks and manual review of the affected guidance and examples. Skill changes also need reference format validation and scenario review. For contributor-tool changes, test actual output, invalid inputs, concurrent access and protection against overwrites, then run applicable lint/format checks. Do not add tests that assert editorial wording or mirror the implementation. Do not claim that CI ran remotely when only local commands ran.

Keep Markdown link parsing and HTML attribute parsing separate. Use CommonMark tokens for actual
Markdown links and the standard-library HTML parser for src/href attributes. HTML comments and
data-src attributes do not route resources. Invalid UTF-8 must fail aggregate validation with
file-specific diagnostics while allowing other documents to be checked. Do not replace decoding
errors with lossy text or suppress a failed package as successful validation.

Use the repository checker's shared local-target parser for both document checks and resource
reachability. Report malformed URLs as validation failures and continue checking independent links.
Reject symbolic Markdown documents and entrypoints before reading their targets. A package with
symbolic resources fails its portability inventory before link traversal. Keep repeated diagnostics
from the package and document passes consolidated in the aggregate result.

Before delivery, confirm that the requested scope is implemented, affected guidance describes current behavior, new/changed groups have usable prompts, referenced resources resolve, and reported checks actually ran. Distinguish mechanical validation, researched factual confidence, manual scenario review, and actual domain execution. State remaining external setup or blocked verification concretely rather than declaring unsupported completeness.

## Git, privacy, and delivery

Work directly on `main`. This repository has no feature-branch or pull-request workflow. Do not create branches, worktree branches, pull requests, automated dependency PRs or merge commits. Keep exactly one parentless commit reachable from `main`, containing the complete reviewed repository snapshot. Each requested delivery replaces that snapshot rather than adding a child commit. Use the real configured human author and a simple, short English subject such as `update skills`. Do not add a message body, co-author trailers, generated-by footers, agent names, research source names or third-party attribution. These repository-specific rules take precedence over optional branch and conventional-message workflows in the portable Git skill.

The owner explicitly authorizes rewriting and force-pushing `main` to maintain this single-commit
snapshot for requested repository deliveries. This standing authorization includes the owner's
pending repository edits, even when they were made before the current task. Review the entire
worktree, including tracked changes and legitimate new source files, and include those owner edits
in the same snapshot unless the owner explicitly excludes them. Do not leave a reviewed owner
change unpublished merely because it was not authored during the agent's task. Exclude private,
generated and temporary artifacts under the rules below.

Record the actual remote main SHA, inspect incoming changes and stage the reviewed delivery files.
Create the replacement root commit from the reviewed index without parents, preserving the complete
existing source tree and including the authorized pending owner changes. Always finish a repository
delivery with the push, rather than stopping at a local commit.
Update local main with an expected-old-SHA check. Push only main with an explicit
`--force-with-lease=refs/heads/main:<observed-remote-sha>`. Never use an unconditional force push or
silently advance a rejected lease. Inspect and preserve unexpected remote changes before retrying.
Verify local and remote main resolve to the replacement root, its reachable commit count is one,
its message/author meet this contract and actual CI succeeds before reporting success.

Stage only reviewed files. Check the staged diff, ignored files, temporary artifacts, logs, credentials, signing material, personal data and package archives. Never commit `.venv`, caches, build output, runtime files or secrets. Keep lockfiles, sanitized examples, source assets and required wrapper tooling. A `.gitignore` cannot protect an already tracked secret. Never erase unrelated user changes. The main-snapshot authorization above applies only to `paulocoutinhox/skills`. Other repositories, tags, releases, deletion and publication still require their own task authorization. Keep the final report factual about validation and any remaining external setup.

### GitHub repository templates

Maintain `.github/ISSUE_TEMPLATE/bug-report.md`, `.github/ISSUE_TEMPLATE/feature-request.md`, `.github/ISSUE_TEMPLATE/other.md` and `.github/RELEASE-TEMPLATE.md` in the repository itself. Use the Git skill's matching bundled assets and adapt issue fields to skill/client reporting. The two copies serve separate purposes: one is the portable template and the other is the active repository configuration. Review both when changing shared fields. Do not maintain duplicate YAML issue forms for these same categories. The release template follows FastKit's Announcements and Changes format. The Git skill owns template conventions; this section records the actual repository layout.
