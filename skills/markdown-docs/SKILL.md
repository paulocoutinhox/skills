---
name: markdown-docs
description: Create, rewrite, organize or audit README files, documentation trees and every Markdown page in one clear pattern. Use for a repository or package README with its value proposition, centered branding, flat live CI badges, topics, install and usage; for a docs folder with its indexes, guides and reference pages; and for any other .md an agent writes, such as a guide, a how-to, a contributing page or an index. Covers titles with one emoji, plain section anchors, index tables, easy English, one paragraph per line, code blocks with a language, docs that describe only what exists now, and checks of links, anchors, tables and rendering.
license: MIT
---

# Markdown Docs

Write Markdown that a person and an AI agent can both read once and act on. A README is the landing page that helps a visitor decide whether the project fits and take the first useful step. A docs tree is the path from that page to every guide and reference page. Every other Markdown page follows the same page pattern, so the whole project reads as one set.

Describe the inspected revision, never a planned project, and only what exists now. Write in English by default unless the owner or the repository chooses another language. Use the project's real terms and keep the owner's brand.

## Scope and related skills

This skill owns the content, structure and pattern of README files, docs trees and other Markdown pages, plus badge presentation, topic choice and the checks that prove a page works. It does not own source code, CI configuration, release publication, issue templates, the format of an Agent Skill or of a Kanban board, or a documentation site generator's configuration.

| Related skill | Use when needed and exchange |
| --- | --- |
| [`git`](https://github.com/paulocoutinhox/skills/blob/main/skills/git/SKILL.md) | CI workflow and job names, repository setup, issue and release templates, and authorized Git delivery. Give it the badge targets and the docs diff. Receive the real workflow filenames, branch, run status and delivery evidence. |
| [`code-developer`](https://github.com/paulocoutinhox/skills/blob/main/skills/code-developer/SKILL.md) | The code inside examples and the language profiles. Ask for the real API, commands and expected output, and use those facts in the pages. |
| [`npm-library`](https://github.com/paulocoutinhox/skills/blob/main/skills/npm-library/SKILL.md) / [`pypi-library`](https://github.com/paulocoutinhox/skills/blob/main/skills/pypi-library/SKILL.md) | Package metadata, installed-consumer examples and publication state. Receive the exact package name, supported runtime and registry URL. |
| [`code-review`](https://github.com/paulocoutinhox/skills/blob/main/skills/code-review/SKILL.md) | A review of impact beyond the docs. Give it the changed paths and their consumers. |
| [`skill-creator`](https://github.com/paulocoutinhox/skills/blob/main/skills/skill-creator/SKILL.md) | Writing or changing an Agent Skill, whose `SKILL.md` has its own format. Receive the real skill inventory for a README catalog. |
| [`kanban-board`](https://github.com/paulocoutinhox/skills/blob/main/skills/kanban-board/SKILL.md) | A `KANBAN.md` board, whose layout is fixed by that skill. |

Use a related skill only for work in scope. Prefer its verified local entrypoint. The public link names the package and is not a required download. Never claim a skill was loaded when it was not. When one is missing, finish the independent work with native tools and primary docs, and report what is missing.

## Establish the contract

Identify the repository and revision, the audience, public or private visibility, language, the files to write and whether the request is creation, refresh, audit or translation. Read `AGENTS.md`, contribution rules and any written documentation convention first. **A project's own written docs rules win over this skill's defaults.** Where they differ from this pattern, follow the project and mention the difference once in the report.

Read the implementation and metadata before writing. Use [project inspection](references/inspection.md) to find the real source, tests, manifests, commands, CI, releases, docs, logo and topics. Prefer the implementation for behavior and the built package for what consumers get. CI configuration shows intended coverage, and run results show observed coverage.

With partial access, finish the verified parts and report the missing evidence. A draft from requirements alone keeps planned behavior apart from what exists. Never invent a package, badge, platform, license, command, URL, option or roadmap. Audit mode produces findings without edits unless fixes are requested.

## Pick the kind of page

| Kind | What it does | Pattern |
| --- | --- | --- |
| Main README | Presents the project, gives the quick start and links the docs once | [README layout](references/readme-layout.md) and [badges and topics](references/badges-and-topics.md) |
| Docs index, `docs/README.md` | Lists the blocks of the docs in tables | [Docs tree](references/docs-tree.md#the-index-of-the-docs) |
| Block index, `docs/<block>/README.md` | Lists the pages of one block in tables | [Docs tree](references/docs-tree.md#the-index-of-a-block) |
| Guide | Explains a concept: what it is, how it works, when to use what, with examples | [Docs tree](references/docs-tree.md#guides) |
| Reference page | Lists every function, type, option, default, event and error of one module, or every key of one file, or every command | [Docs tree](references/docs-tree.md#reference-pages) |
| Other Markdown, such as `CONTRIBUTING.md` | One reader task | The page pattern below |

A small project may need only a README. Add a docs tree when the README would otherwise grow past a landing page, and keep its depth to what the project really has.

## The page pattern

Every page follows these rules, which [writing style](references/writing-style.md) explains with examples:

- **The title starts with one emoji,** such as `# 🎨 Rendering`, and the first paragraph says what the page covers.
- **Section headings carry no emoji,** so their anchors stay plain words. GitHub drops an emoji from an anchor and leaves a leading hyphen, so `## 🚀 Project` links as `#-project`. The main README keeps its emoji section headings by the owner's default, as [README layout](references/readme-layout.md) describes, unless the project's own rules say otherwise.
- **Reserved words go in backticks:** Code, names, paths, keys, values and commands.
- **Every sentence, heading, title, list item and descriptive table cell starts with a capital letter.** When it would start with code or another naturally lowercase term, a describing word comes first: "The `publish` command…", never "`publish`…".
- **Every code block names its language,** such as `bash`, `python`, `json` or `text`.
- **Easy English:** Short sentences, common words, one idea per sentence, every term explained where it first appears, and a code example for every capability.
- **One paragraph is one line.** Markdown prose is never hard-wrapped, and no semicolon joins two sentences.
- **Only what exists now.** No history, no before and after, no dated change notes. Git holds the history.
- **For people and agents alike.** A reader who knows only the project guide and the docs tree finds and uses every part without opening the source.
- **One subject lives in one page.** Another page links to it instead of repeating it.

## Build the docs tree

The docs form one tree that a reader walks from the top: the main README links the docs once, through `docs/README.md`, whose tables lead to the index of each block, `docs/<block>/README.md`, whose tables list its pages. Index tables have three columns, `Name`, `Description` and `Link`, with rows in alphabetical order of their names and the path of the page as the link text. A table never mixes guides with reference pages: each kind gets a section of its own. [Docs tree](references/docs-tree.md) has the layout, the rules of each kind of page, the templates and a worked tree.

## Write a README

Answer the visitor's questions in order: what is it, does it fit my problem, how do I start, where do I learn more. The default header is a centered linked logo, a centered title, a centered one-sentence subtitle, then centered flat badges, with the badges always after the subtitle. A symbol-only logo needs a visible name, and an approved wordmark that holds the name serves as the title. Do not generate or redesign branding during a docs edit.

Explain real features, prerequisites, the first useful example, its expected output and the link to the docs. Include screenshots, architecture, configuration, platforms, contributing, support, donation and license only when they add verified value. Do not add empty sections, decorative noise, a duplicate feature list, a task diary, a generic FAQ or roadmap promises. [README layout](references/readme-layout.md) owns the header, the sections, catalogs and quick starts, and the [README template](assets/readme-template.md) is a starting outline.

Review the project before choosing badges or topics. A badge is a status or metadata image, a topic is hosted discovery metadata, and a Git tag is a reference to a Git object. Use dynamic CI badges for real workflows linked to their run history, never a fake passing badge, and recommend only topics that match real capabilities. [Badges and topics](references/badges-and-topics.md) owns the selection rules, URL patterns and checks. Changing hosted topics needs authorization, and CI changes go through the Git skill.

## Produce and verify

1. Inspect the project and the existing docs, and record the evidence for each material claim.
2. Plan the pages: the kind of each, the tree, the index rows and what moves or merges so that each subject lives in one page.
3. Write each page in the page pattern, with real commands and examples. Separate optional setup, source builds and production deployment. Avoid examples that change global state or publish.
4. Check the result with [verification](references/verification.md): commands, links and their headings, table cells, titles, section headings, code block languages, index coverage, and the rendered page on the real host.
5. Deliver. In audit mode, findings and proposed fixes. Otherwise the edited files and only the authorized metadata changes. State the revision inspected, the checks that ran, the claims not verified and any handoffs. Git owns committing and pushing.

Worked case: a library has a `README.md` of 600 lines that mixes a quick start, every option of its API and a migration story. The README keeps the presentation, the quick start and one link to `docs/README.md`. The options move to a reference page in `docs/reference/`, the concepts to guides in `docs/guides/`, each block gets its index, and the migration story goes, because the docs describe only the current version. Every moved anchor that other pages linked is updated in the same change.

Boundary case: only the README is accessible. Check its clarity against the verified files and metadata, and leave unsupported claims and unrun commands explicit. Do not invent a docs tree for code you cannot see, or claim that an install was tested.

See [source notes](references/sources.md) and [license](LICENSE.md).

## Resources

| Read | When |
| --- | --- |
| [Project inspection](references/inspection.md) | Before writing any page: where each kind of claim gets its evidence |
| [Writing style](references/writing-style.md) | Writing or reviewing any page: titles, headings, backticks, code blocks, easy English, one-line paragraphs, the present only |
| [Docs tree](references/docs-tree.md) | Building or reorganizing a docs folder: indexes, guides, reference pages, links, a worked tree |
| [README layout](references/readme-layout.md) | Writing a README: header, sections by project type, quick start, catalogs, monorepos |
| [Badges and topics](references/badges-and-topics.md) | Choosing badges and repository topics |
| [Verification](references/verification.md) | Before delivery: commands, links, anchors, tables, rendering, package READMEs, the checks of a docs tree |
| [README template](assets/readme-template.md), [docs index template](assets/docs-index-template.md), [guide template](assets/guide-template.md), [reference page template](assets/reference-template.md) | Starting a page |
| [Sources](references/sources.md) | Where each fact comes from and when it was checked |
