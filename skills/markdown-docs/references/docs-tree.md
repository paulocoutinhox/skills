# The docs tree

Read this when you create or reorganize a project's docs folder, or add a page to it. The pattern comes from the docs tree of a large multi-platform project, where dozens of guides and reference pages are reached from one main README. Adapt its depth to the project: a small project may need one index and a few pages.

## The shape

```text
README.md                 Presents the project, gives the quick start and links docs/README.md once.
docs/
  README.md               The index of the blocks: one table for guides, one for reference.
  <block>/
    README.md             The index of one block: its guides and its reference pages, in separate tables.
    <page>.md             A guide or a reference page.
```

A block is one area of the project, such as `core`, `graphics`, `network` or `tools`, named after the project's own areas. Reference blocks, such as `api` or `reference`, hold reference pages only. Page and folder names are lowercase with hyphens, such as `docs/platform/native-plugins.md`.

GitHub shows the README of the folder a reader opens, and it surfaces a repository's README from `.github`, the root and `docs`, in that order. So a root `README.md` stays the landing page, and `docs/README.md` is what a reader sees on opening the docs folder. Do not put a `README.md` in `.github` unless it is meant to replace the root one.

## The index of the docs

The file `docs/README.md` follows the page pattern: a title with one emoji, then a first paragraph that says how the docs are organized and where a new reader starts. Then one section per kind, each with one table:

```markdown
# 📚 Documentation

The guides explain how each part of the project works, and the reference lists every module, setting and command. New here? Start with the [quick start](../README.md#-quick-start), then the [core guide](core/README.md).

## Guides

| Name | Description | Link |
| --- | --- | --- |
| 🔊 Audio | Plays sounds and music through buses with effects. | [`audio/README.md`](audio/README.md) |
| ⚙️ Core | Runs the app: the main loop, events, timers and jobs. | [`core/README.md`](core/README.md) |

## Reference

| Name | Description | Link |
| --- | --- | --- |
| 📖 API | Every module, with its functions, options, events and errors. | [`api/README.md`](api/README.md) |
```

In this index, a row's name may carry the emoji of its block's title, so the reader matches the row with the page it opens.

## The index of a block

The file `docs/<block>/README.md` has the block's title and a first paragraph that says what the block covers, then a `Guides` table and, when the block has them, a reference table such as `API`. Rows are the pages of the block:

```markdown
# ⚙️ Core

The core runs an app: the main loop, events, timers and background jobs.

## Guides

| Name | Description | Link |
| --- | --- | --- |
| Events | How parts of an app talk without knowing each other: publishing, listening, priorities and owners. | [`events.md`](events.md) |
| Timers | Delays and repeats that follow the pause and end with their owner. | [`timers.md`](timers.md) |

## API

| Name | Description | Link |
| --- | --- | --- |
| `app.events` | Every function, option and event of the events module. | [`../api/events.md`](../api/events.md) |
```

The rules of every index table:

- Three columns, `Name`, `Description` and `Link`, in that order.
- Rows in alphabetical order of their names.
- The link text is the page's path in backticks, relative to the index, so the reader sees where the page lives.
- Each description is one sentence or two that say what the page covers, in the words of its first paragraph.
- Guides and reference pages never share a table. Each kind has its own section.
- Every page of the block appears in its index, and every reference page appears in both its block's index and the reference index.

## Guides

A guide explains a concept: what it is, how it works, how its parts fit together and when to use what. It shows code for every capability it explains, with complete examples. It links to the reference page for the full list of options instead of repeating them, so a subject lives in one page. Use [the guide template](../assets/guide-template.md).

## Reference pages

A reference page lists everything of one thing: every function, type, method, property, option, default, event and error message of one module, or every key of one file, such as a manifest, or every command with its options and result. It opens with a table of what it lists, then one section per item. It links to the guide for concepts instead of explaining them. Use [the reference page template](../assets/reference-template.md).

When two modules are siblings, such as the 2D and 3D versions of one system, their reference pages follow one outline, so a reader who knows one finds the same section in the other.

## Links

- Use relative links between pages, resolved from the file that holds them. GitHub turns relative links into links on the current branch, and they keep working in a clone.
- Link to a section with its anchor, such as `graphics/text.md#line-breaking`, and check that the heading exists.
- A page that moves, or a heading that changes, takes every link to it along in the same change.
- Link the docs from the main README once, through `docs/README.md`, not to every page.

## Checks a project can automate

A project with a large tree can run these checks in its own test suite, as the project behind this pattern does. The skill describes them as what to verify, and adds no checker to a project unless the owner asks:

- The tree: every page is reachable from `docs/README.md`, and every block folder has its `README.md`.
- Every relative link reaches its file, and every anchor reaches a heading of that file.
- Every table row has as many cells as its header, since GFM drops extra cells and fills missing ones without any warning.
- Every page starts with a title that starts with an emoji, and no section heading carries one.
- Every code block names its language.
- Every paragraph is one line, and no semicolon joins two sentences.
- Index tables have the three columns, sorted rows and paths as link text, and never mix guides with reference pages.
- Every module of the code has its reference page, listed in both indexes.

[Verification](verification.md) says how to check each one by reading or with the project's tools.

## Worked tree

A command-line tool with a library inside grows past one README:

```text
README.md                 Project, install, quick start, link to docs/README.md.
docs/
  README.md               Guides: Configuration, Plugins. Reference: CLI, Library API.
  configuration/
    README.md             Guides: Config files, Environment variables.
    config-files.md
    environment-variables.md
  plugins/
    README.md             Guides: Writing a plugin.
    writing-a-plugin.md
  reference/
    README.md             Reference: Commands, Config keys, Library API.
    commands.md
    config-keys.md
    library-api.md
```

The guide `config-files.md` explains how files are found and merged, with an example file, and links to `../reference/config-keys.md` for every key. The reference `config-keys.md` lists each key with its type, default and an example, and links back to the guide for how merging works. Nothing is written twice.

## Sources

Checked on 2026-12-02: [About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) for where GitHub surfaces a README, [basic formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) for relative links and anchors, and the [GFM tables extension](https://github.github.com/gfm/#tables-extension-) for cell counts. The tree, index and page rules come from the docs of a large project that checks them in its tests. See [sources](sources.md).
