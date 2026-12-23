# Verification and delivery

## Test the first useful reader journey

Verify the exact revision and intended platform before testing. Use an isolated directory or environment for installs and consumer examples. Check prerequisites, the real installation command, working directory, public entrypoint, expected output and any required local setup. Use only commands and dependencies the project actually uses. A library should be tested as an installed consumer when practical, not only by importing from its source root. A service example must use local/test credentials and must not deploy or send real transactions. Do not install globally or run destructive examples merely to validate documentation.

Record separately: command inspected, command executed and result observed. If execution is unavailable because of missing tools, network access, hardware, credentials or authorization, report the exact missing prerequisite. Never say a command worked if only its syntax was read. If an example fails, distinguish README error, environment mismatch and implementation bug. Fix the README if it is wrong; do not silently change application behavior unless authorized.

## Check Markdown and paths

Use the project's Markdown parser, linter and renderer where available, and its own docs tests when it has them. Verify every actual link and image, including reference definitions, HTML src/href/srcset, relative paths and exact case. For srcset, parse actual image candidates rather than treating the full attribute as one filename. Check host sanitization and rendering, not just parsing. Resolve local links from the containing document. Check anchors after emoji headings and duplicate headings on the actual renderer. Do not treat code-fenced examples as live links. Check external destinations within available network and authorization; a URL returning an authentication page is not confirmed public. Test logo and badge loading, not just HTTP success.

If a README is included in a package, inspect the actual built package and registry display. A repository-relative image can work on GitHub but fail in a registry even if the image exists inside the archive, because the registry may not resolve package-local URLs. Inspect the actual renderer and published content. Use stable version-appropriate absolute public URLs where required. For PyPI, check actual metadata and use configured `twine check` on built distributions when available; it checks description rendering metadata, not every external link. For npm, inspect the actual package README in the tarball and registry rendering. Delegate packaging details to the relevant library skill. Test branch/tag URLs and ensure private resources are not exposed. Do not publish a package just to test the page. The code inside examples follows the code-developer skill's language profiles when available.

## Check a docs tree

Check each rule of the [docs tree](docs-tree.md) and the [writing style](writing-style.md) by reading the files, or with the project's own tools and tests. Do not add a checker to the project unless the owner asks.

- **The tree.** Start at `docs/README.md` and follow the index tables. Every page of every block is reached, and every block folder has its `README.md`.
- **Links and anchors.** Resolve every relative link from the file that holds it, with exact case, and check that each `#anchor` matches a heading of the target as GitHub builds it: lowercase, spaces to hyphens, punctuation and emoji removed, `-1` for a repeat. Skip links inside code blocks.
- **Tables.** Every row has as many cells as its header. GFM does not reject a wrong row: it drops extra cells and fills missing ones with empty cells, so the only sign is lost content in the rendered page. Count unescaped pipes, and remember that `\|` stays inside its cell.
- **Titles and headings.** Each page has one level-one title that starts with an emoji, and no section heading has one, except the README sections by the owner's default.
- **Code blocks.** Every opening fence names a language.
- **Prose.** Every paragraph is one line, and no semicolon joins two sentences outside code.
- **Capital first letters.** Every title, heading, sentence, list item and descriptive table cell starts with a capital letter, with a describing word before any code or lowercase name it would start with. Cells that hold only code stay as written.
- **Indexes.** Three columns `Name`, `Description` and `Link`, rows sorted by name, paths as link text, and no table that mixes guides with reference pages. Every module of the code has its reference page in both its block's index and the reference index.
- **The present only.** No page tells what changed, what was renamed or what came before.

## Rendered acceptance

Preview the actual host when possible, not only source text. Check both themes, narrow/mobile and desktop widths, heading hierarchy, images, alt text, code blocks, badge legibility and click targets, tables and navigation. Confirm that the subtitle follows the title (or wordmark) immediately and every header badge appears below the subtitle. Use a clean session for public-link checks if available. If the renderer cannot be reached, distinguish source/link validation from an actual visual preview. A local Markdown renderer can help but does not prove host sanitization or registry behavior. Record source-only validation distinctly from preview in the actual host. Check the first useful action from a clean environment when authorized; never imply an example ran merely because a code fence or file exists.

## Final review and handoff

Review the complete diff for contradictions, redundant sections, outdated version references, stale commands, invented features, broken links and placeholders. Confirm the catalog matches the real inventory, if present. Confirm the README has an identifiable purpose, a first useful action and accurate supporting documentation. Preserve approved visuals, owner changes, legal notices and stable links.

For substantial changes, do separate review passes for factual evidence, reading order and redundancy, commands/examples, links/rendering, and related metadata/scope. These are manual review concerns, not a claim that every environment was executed. Report the target revision, changed paths, observed checks, failures, untested platforms and any pending topic/CI/registry handoffs. A Git commit or CI result is delivery evidence, not evidence that every README claim is true.

Example: a repository README has a valid relative logo and live CI badge, but the registry cannot resolve the logo. Verify the actual rendering contract and use a public version-appropriate URL if needed; simply including the image in an archive may not fix it. Report which surface was tested. Do not create separate READMEs without a real packaging need.
