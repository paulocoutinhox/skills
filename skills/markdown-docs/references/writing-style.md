# Writing style of every page

Read this when you write or review any Markdown page. It explains the page pattern of the entrypoint with examples. A project's own written docs rules win where they differ, and the report names the difference.

## Title and first paragraph

The title is the only level-one heading. It starts with one emoji that fits the subject, then the page's name in plain words:

```markdown
# 🎨 Rendering

Rendering covers the GPU device, textures, render targets and the pixel density of the window. Read it before you draw your first sprite.
```

The first paragraph says what the page covers and, when it helps, what to read first. A reader who stops after it knows whether the page is the right one. Do not open with a table of contents, a badge row or a note about the page itself.

Pick emoji that point at the subject, such as 🎨 for graphics, 🔊 for audio, 📦 for packaging or 📖 for a reference page, and keep one emoji per subject across the tree. An emoji is decoration for the eye, not information, so the words of the title still name the page.

## Section headings and anchors

Section headings carry no emoji. A heading's anchor is what other pages link to, and GitHub builds it from the heading text: letters become lowercase, spaces become hyphens, other punctuation is removed and repeats get `-1`, `-2`. An emoji is removed too and leaves its hyphen, so `## 🚀 Project` links as `#-project`, while `## Quick start` links as `#quick-start`. Plain headings give plain anchors that a person can guess.

- Keep heading levels in order: `##` for sections, `###` inside them. Do not use bold text in place of a heading.
- Keep headings unique on a page, since a repeat gets a `-1` anchor that is easy to miss.
- When a heading changes, update every link to its anchor in the same change.

The main README is the one exception by default: its level-two sections start with one emoji, as [README layout](readme-layout.md) describes, and links to them use the anchor GitHub makes, such as `README.md#-install`.

## Capital first letters

Every title, heading, sentence, list item and descriptive table cell starts with a capital letter, so each one reads as a real sentence or name. When the natural first word is code, a path, a command, a key, a language keyword or a name that writes itself in lowercase, put a describing word before it and let the term follow. Never capitalize the term itself, because that changes its spelling.

| Starts lowercase | Starts with a capital |
| --- | --- |
| `` `publish` uploads only missing versions. `` | `` The `publish` command uploads only missing versions. `` |
| `` `/studio/<language>` opens the editor. `` | `` The route `/studio/<language>` opens the editor. `` |
| `` - `cache.maxEntries`: the size of the cache `` | `` - `cache.maxEntries`: The size of the cache. `` |
| `## zlib compression` | `## Compression with zlib` |

A table cell or list item that holds only code, such as a key in the first column of a reference table, is code and stays as written. The cell beside it that describes the key is prose and follows the rule.

## Reserved words and code

Put code, names, paths, keys, values, commands and options in backticks, so they never read as part of the sentence: "Set `window.width` in `app.json`." A link to a file shows its path in backticks when the path is the useful text, as in index tables.

Every code block names its language, such as `bash`, `powershell`, `python`, `json`, `yaml`, `toml`, `lua`, `cpp` or `text` for plain output. GitHub uses the name for syntax highlighting, and a reader and an agent both know at once what the block is. To show a block that itself holds three backticks, open the outer block with four.

Every capability has an example a reader can copy, with its real calls and options. Show the expected result when it is not obvious. A command example has no shell prompt, so it copies cleanly.

## Easy English

- Short sentences, with one idea each.
- Common words. Keep a technical term only when it is the name people use, such as an API field, a command or a standard, and explain it where it first appears.
- Concrete verbs and the real names of things, with the same word for the same idea on every page.
- No semicolon joins two sentences. End one sentence and start the next.
- No marketing words, fake endorsements or comparisons the evidence does not support.

Before: "Leverage the robust caching layer to supercharge throughput; it's highly configurable." After: "The cache keeps answers in memory, so a repeated request skips the server. Set its size with `cache.maxEntries`."

## One paragraph is one line

Markdown joins the lines of a paragraph when it renders, so a hard-wrapped paragraph looks the same to a reader but makes every edit move the line breaks of the whole paragraph, and makes a diff hard to read. Write each paragraph, list item and table row on one line, and let the editor wrap the view.

When a project already wraps its prose at a fixed width by a written rule, follow that rule in its files.

## Only what exists now

Docs describe the current version: what it is, how it works and how to use it. They hold no history, no "before and after", no "this used to", no renamed or removed names, no migration stories and no dated change notes. Git keeps the history, and a release note belongs to the release, not to the guides. A removed feature leaves the docs with its code. A limit of today is written as a limit, not as a promise.

## For people and agents alike

Write so that a reader who knows only the project's guide for contributors, such as `AGENTS.md`, and the docs tree finds and uses every part without reading the source. That means:

- Every capability has its page, reachable from the top of the tree.
- Each page says what it covers in its first paragraph, so a reader or an agent can tell from the index row and the first paragraph whether to open it.
- Names, paths and options in pages match the code exactly, in backticks.
- Examples are complete enough to run.

## Sources

Checked on 2026-12-02: [GitHub basic formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) for the anchor rules, a rendered GitHub README whose `## 🚀 Project` heading got the id `user-content--project`, and [GitHub code blocks](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks) for language names and nested fences. See [sources](sources.md).
