# Sources and format ownership

External sources were verified on **2026-11-05**. The skill is an original operating
procedure for the owner's single-file board format. It does not reproduce an entire guide, book or
third-party implementation.

| Source | How it is used |
| --- | --- |
| Owner-provided single-file board prototype | Design context. The single-file idea, six-column table, cell content, marker names, status and priority values and complexity range come from this prototype. Its scripts and workflow are not distributed here. |
| [The Kanban Guide, May 2025](https://kanbanguides.org/the-kanban-guide/2025.5/) | Workflow, WIP, service expectation and flow measures. Supports separating a visual tracker from an actual operating practice. It does not require six columns, a 1–10 complexity scale or this file format. |
| [Kanban University official method guide](https://kanban.university/kanban-guide/) | Explicit policies, WIP and pull. Informs locally agreed capacity, pull criteria and visible working agreements. This is a distinct publication from the May 2025 guide. |
| [GitHub Flavored Markdown specification](https://github.github.com/gfm/#tables-extension-) | Table, inline-content, raw-HTML and escaping rules. The six-column board uses inline cells, not nested block content. GitHub adds sanitization beyond the syntax specification. |
| [GitHub tables](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables) | Actual table headers, delimiters and alignment. Does not promise a fixed column width, responsive layout or drag and drop. |
| [GitHub section links](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#section-links) | Checked on 2026-11-25. GitHub makes a heading's link target by lowercasing it, turning spaces into hyphens, removing other punctuation and adding `-1`, `-2` to repeats. A GitHub render of this repository's `Git single-root snapshot` heading gave the id `user-content-git-single-root-snapshot`, so hyphens stay and `### KB-001` links as `#kb-001`. |
| [VS Code Markdown](https://code.visualstudio.com/docs/languages/markdown) and its [slugify source](https://github.com/microsoft/vscode/blob/main/extensions/markdown-language-features/src/slugify.ts) | Checked on 2026-11-25. The preview, outline, header completions and link checks use headings. The source copies GitHub's slug rules. Running its regex locally turned `KB-001` into `kb-001`, and a heading that also holds the title gets an id that changes with the title. |
| [VS Code issue 183343](https://github.com/microsoft/vscode/issues/183343) and [issue 215455](https://github.com/microsoft/vscode/issues/215455) | Checked on 2026-11-25. Targets made with `<a name>` do not scroll in the VS Code preview, and the maintainer points to `id` instead. This is why card links target headings, not HTML anchors. |
| [Daniel S. Vacanti, Actionable Agile Metrics for Predictability](https://actionableagile.com/books/aamfp/) | Further reading on flow and predictability. It is not quoted as proof of a particular rule. |
| Maintenance of a real board, up to 2026-12-02 | About 420 cards in six columns and about 11,000 lines, cards in Portuguese. The reading method, the record-bounded `Finished` pattern, the `tasks?` count pattern, the rebuild of the rows and the mistakes in [large boards](large-boards.md) come from it. |
| [Python `re` module](https://docs.python.org/3/library/re.html) | Checked on 2026-12-02. Negative lookbehind `(?<!\\)`, negative lookahead `(?!...)`, `re.MULTILINE` and `re.split`, which the large-board patterns use. |
| [Agent Skills specification](https://agentskills.io/specification) | Portable frontmatter and supporting-resource structure. Skill installation is separate from editing a user's board. |

The owner's format opens with the fixed title `# Project Kanban` and the board, keeps every rule
after the card records and the archive as the last section, keeps the file out of version control
unless asked, accepts common terms without blocking, orders every column except DONE by priority and
ID and DONE by most recent completion, and moves done cards to the archive with a dated `Archived`
field more than 30 days after they finish. The empty template, explicit rough defaults,
one-cell-per-visible-card rule, manual ID reservation, conflict procedure, evidence labels and
same-file withdrawal records, and the mapping of common type, status and priority words, are this
skill's operating conventions. They are not certification requirements or universal Kanban rules.
Card links rely on heading link targets, which GitHub and the VS Code preview make the same way.
Renderers that do not make ids from headings, or make them differently, cannot follow those links.

Actual GitHub/editor appearance and jump behavior need their target preview. No external
tracker, production account, paid service or automated source-maintenance process is needed.

Only the user requests revisions to stored guidance. Native Git/editor tools can inspect real work,
but this skill ships no executable file or synchronization service. The example script of [large boards](large-boards.md) is Markdown that the agent copies into its own scratch folder, never into the project. See [license](../LICENSE.md).
