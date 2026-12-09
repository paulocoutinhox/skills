# Reading and editing a large board

Read this before an edit that reorders or recounts more than a few cells, and for any board too long to check by eye, such as one with dozens of cards. The method comes from maintaining a real board of about 420 cards in six columns, about 11,000 lines, with card text in Portuguese and headers such as `| TODO (291 tasks) | ... | DONE (95 tasks, 30 days) |`. Every pattern below ran on that board, and on 2026-12-02 the [example script](#an-example-script) checked a copy of it, rewrote it byte for byte unchanged, put a shuffled copy with wrong counts back in order, and reported a record whose status had changed without its cell. The regular expression syntax was checked against the Python `re` docs on 2026-12-02 (see [sources](sources.md)).

## Where the method lives

The method lives in this reference, not in a file of the project. The skill adds no parser, CLI or board check to a project. For a large board, the agent writes the [example script](#an-example-script) as a temporary file in its own scratch folder outside the project, runs it with uv, and never commits it or copies it into the project. A helper script kept only in a scratch folder was lost when the machine restarted, so the agent rewrites it from here whenever it is gone.

The card records stay the source of truth. The script only reorders cells, rewrites the counts and reports where the board and the records disagree. It never decides a status, a date or a priority.

## Read the board

1. Take only the text between `<!-- KANBAN:BOARD:START -->` and `<!-- KANBAN:BOARD:END -->`. Check that each marker appears exactly once in the file, and stop when one is missing or repeated.
2. Keep the lines that start with `|`. The first is the header, which starts with `| TODO`. The second is the separator. The rest are rows.
3. Split each row into cells on pipes that no backslash escapes, `re.split(r"(?<!\\)\|", line.strip())[1:-1]`, then strip each cell. A title that holds an escaped `\|` stays in its cell. Stop when a row does not give six cells.
4. A cell of `—` is empty. Rebuild each column as the list of its non-empty cells, from the top row down.

## Read the records

Read the records only between `<!-- KANBAN:CARDS:START -->` and `<!-- KANBAN:CARDS:END -->`, since board cells belong to active records and archived records have none.

Every search for a field stays inside its own record. Split the region into records first, each from its `### KB-n` heading up to the next one, with `^### KB-(\d+)\n((?:(?!### KB-).*\n)*)` in multiline mode, then read `Status`, `Priority` and `Finished` from each record's own text, such as `^- \*\*Finished:\*\* (\S+)`. A single search across the file must keep the same bound, as in `### (KB-\d+)\n(?:(?!### KB-).*\n)*?- \*\*Finished:\*\* (\S+)`. The `(?!### KB-)` at the start of every line stops it at the next card. A pattern without that bound crossed into the next record, gave one card's date to another and put a done card at the bottom of DONE.

Match the record format the board really uses, not the template's. The board behind this method has a `### KB-n` heading with no HTML anchor, as this skill's format does, but an older or hand-made board may differ, and the patterns follow what is written in it.

## Order each column

- **TODO, DOING, BLOCKED, REVIEW and TESTING:** Priority critical, high, medium, low, then the numeric ID ascending. Read the priority word from the cell with `\b(critical|high|medium|low) ·` and the ID with `\[KB-(\d+)`. Compare IDs as numbers, so `KB-1000` comes after `KB-999`.
- **DONE:** The `Finished` date of each record, newest first, then the ID descending. A timestamp compares by its first ten characters, the date. The value `unknown` goes to the bottom, ID descending.

## Recount the headers

Rewrite the count of every column, DONE included, from the rebuilt columns. The count pattern must match the header as it is written: `(TODO|DOING|BLOCKED|REVIEW|TESTING|DONE) \((\d+) tasks?` matches `TODO (1 task)`, `TODO (291 tasks)` and `DONE (95 tasks, 30 days)` alike, and the replacement keeps whatever follows the word, such as `, 30 days)`. Write `1 task` for one card and `N tasks` otherwise. Check that the pattern matched all six headers before writing.

A first pattern that required `tasks)` matched every header but `DONE (95 tasks, 30 days)`, so the DONE count stayed stale without any error, and only the board's own test caught it. That is why the check that all six matched is part of the method.

## Rebuild the table

The table gets as many rows as its longest column, at least one. Each row is `| a | b | c | d | e | f |`, with `—` for a column that has no cell at that row. Put the header, the separator and the new rows back between the board markers, with the blank lines the board had around them, and leave every other byte of the file as it was.

## Add, move and finish a card on a large board

Each operation changes the record first, then its cell, then rebuilds and recounts, all in one edit, so the board and the records never disagree on disk. A status moved in a record without its cell, left that way in the middle of an edit, is exactly the disagreement the check below reports.

- **Add a card.** Append its full record right before `<!-- KANBAN:CARDS:END -->`, in the format the board's other records use. Advance `Next ID` in the working agreements. Add its cell to the end of its column, then rebuild, which moves it to its place.
- **Move a card.** Change the `Status` field inside its own record, with the fields the new status needs. Move its cell to the end of the new column, then rebuild.
- **Finish a card.** Add `Finished` with the actual date. Rewrite `Progress` with the evidence, such as the CI run and the commits. Tick only the acceptance criteria that evidence proves. Move the cell to DONE, then rebuild.

The done window and the archive stay as the entrypoint describes: archiving moves a whole record, which the agent does by hand, and the script then rebuilds and recounts.

## Check after every edit

- Run the script in check mode after the edit. It fails when a cell names no active record, a cell sits in a column other than its record's status, an active record has no cell or more than one, a cell's priority differs from its record's, a done card lacks `Finished`, or `Next ID` is not above the highest ID in the file.
- When the project has its own check of the board, such as a repository test that reads `KANBAN.md`, run it too. Its result is the project's word on the board.
- Never trust a quick edit of the table by hand on a large board. Rebuild and recount through the method, then check.

## An example script

Python run with uv, kept in the agent's scratch folder. The command `uv run board.py <path>/KANBAN.md --check` only reports, and without `--check` it also writes the reordered board when the checks pass. It writes nothing when a check fails:

```python
# /// script
# requires-python = ">=3.11"
# ///

import re
import sys
from pathlib import Path

BOARD_START = "<!-- KANBAN:BOARD:START -->"
BOARD_END = "<!-- KANBAN:BOARD:END -->"
CARDS_START = "<!-- KANBAN:CARDS:START -->"
CARDS_END = "<!-- KANBAN:CARDS:END -->"
COLUMNS = ["TODO", "DOING", "BLOCKED", "REVIEW", "TESTING", "DONE"]
PRIORITY_RANK = {"critical": 0, "high": 1, "medium": 2, "low": 3}
EMPTY = "—"
CELL_SPLIT = re.compile(r"(?<!\\)\|")
CELL_ID = re.compile(r"\[KB-(\d+)")
CELL_PRIORITY = re.compile(r"\b(critical|high|medium|low) ·")
HEADER_COUNT = re.compile(r"\b(TODO|DOING|BLOCKED|REVIEW|TESTING|DONE) \((\d+) tasks?")
RECORD = re.compile(r"^### KB-(\d+)\n((?:(?!### KB-).*\n)*)", re.MULTILINE)
ANY_HEADING_ID = re.compile(r"^### KB-(\d+)", re.MULTILINE)
NEXT_ID = re.compile(r"\*\*Next ID:\*\* KB-(\d+)")


def region(text: str, start: str, end: str) -> tuple[int, int]:
    if text.count(start) != 1 or text.count(end) != 1:
        raise SystemExit(f"The markers {start} and {end} must each appear exactly once.")

    first = text.index(start) + len(start)
    return first, text.index(end, first)


def field(body: str, name: str) -> str | None:
    match = re.search(rf"^- \*\*{name}:\*\* (.+)$", body, re.MULTILINE)
    return match.group(1).strip() if match else None


def read_records(cards: str) -> dict[int, dict[str, str | None]]:
    records = {}

    for match in RECORD.finditer(cards.rstrip("\n") + "\n"):
        body = match.group(2)
        records[int(match.group(1))] = {"status": field(body, "Status"), "priority": field(body, "Priority"), "finished": field(body, "Finished")}

    return records


def read_board(board: str) -> tuple[str, str, list[list[str]]]:
    lines = [line for line in board.splitlines() if line.startswith("|")]

    if len(lines) < 3 or not lines[0].startswith("| TODO"):
        raise SystemExit("The board needs a header that starts with | TODO, a separator and at least one row.")

    columns = [[] for _ in COLUMNS]

    for row in lines[2:]:
        cells = [cell.strip() for cell in CELL_SPLIT.split(row.strip())[1:-1]]

        if len(cells) != len(COLUMNS):
            raise SystemExit(f"A board row has {len(cells)} cells instead of 6: {row[:80]}")

        for index, cell in enumerate(cells):
            if cell != EMPTY:
                columns[index].append(cell)

    return lines[0], lines[1], columns


def cell_number(cell: str) -> int:
    match = CELL_ID.search(cell)

    if match is None:
        raise SystemExit(f"A cell has no card ID: {cell[:80]}")

    return int(match.group(1))


def problems(columns: list[list[str]], records: dict, text: str) -> list[str]:
    found = []
    seen = {}

    for status, column in zip(COLUMNS, columns):
        for cell in column:
            number = cell_number(cell)
            seen[number] = seen.get(number, 0) + 1
            record = records.get(number)
            priority = CELL_PRIORITY.search(cell)

            if record is None:
                found.append(f"KB-{number:03d} has a cell but no active record.")
                continue

            if record["status"] != status.lower():
                found.append(f"KB-{number:03d} is in {status} but its record says {record['status']}.")

            if priority is None or priority.group(1) != record["priority"]:
                found.append(f"KB-{number:03d} shows another priority than its record ({record['priority']}).")

            if status == "DONE" and not record["finished"]:
                found.append(f"KB-{number:03d} is done without Finished.")

    for number in records:
        if seen.get(number, 0) != 1:
            found.append(f"KB-{number:03d} has {seen.get(number, 0)} cells instead of 1.")

    next_id = NEXT_ID.search(text)
    highest = max((int(value) for value in ANY_HEADING_ID.findall(text)), default=0)

    if next_id is None or int(next_id.group(1)) <= highest:
        found.append(f"Next ID must be above KB-{highest:03d}.")

    return found


def active_key(cell: str) -> tuple[int, int]:
    priority = CELL_PRIORITY.search(cell).group(1)
    return PRIORITY_RANK[priority], cell_number(cell)


def done_key(cell: str, records: dict) -> tuple[int, str, int]:
    number = cell_number(cell)
    finished = records[number]["finished"]
    known = finished != "unknown"
    return (1 if known else 0), (finished[:10] if known else ""), number


def count_label(match: re.Match, counts: dict[str, int]) -> str:
    name = match.group(1)
    count = counts[name]
    word = "task" if count == 1 else "tasks"
    return f"{name} ({count} {word}"


def rebuild(header: str, separator: str, columns: list[list[str]]) -> str:
    counts = dict(zip(COLUMNS, (len(column) for column in columns)))

    if len(HEADER_COUNT.findall(header)) != len(COLUMNS):
        raise SystemExit("The count pattern did not match all six headers. Fix the pattern before writing.")

    new_header = HEADER_COUNT.sub(lambda match: count_label(match, counts), header)
    height = max(1, max(len(column) for column in columns))
    rows = []

    for index in range(height):
        cells = [column[index] if index < len(column) else EMPTY for column in columns]
        rows.append("| " + " | ".join(cells) + " |")

    return "\n".join([new_header, separator, *rows])


def main() -> int:
    path = Path(sys.argv[1])
    check_only = "--check" in sys.argv[2:]
    text = path.read_text(encoding="utf-8")
    board_first, board_last = region(text, BOARD_START, BOARD_END)
    cards_first, cards_last = region(text, CARDS_START, CARDS_END)
    records = read_records(text[cards_first:cards_last])
    header, separator, columns = read_board(text[board_first:board_last])
    found = problems(columns, records, text)

    if found:
        print("\n".join(found))
        return 1

    ordered = [sorted(column, key=active_key) for column in columns[:5]]
    ordered.append(sorted(columns[5], key=lambda cell: done_key(cell, records), reverse=True))
    table = rebuild(header, separator, ordered)
    summary = ", ".join(f"{name} {len(column)}" for name, column in zip(COLUMNS, ordered))

    if check_only:
        print(f"The board agrees with its records: {summary}.")
        return 0

    new_text = text[:board_first] + "\n\n" + table + "\n\n" + text[board_last:]
    path.write_text(new_text, encoding="utf-8")
    print(f"Board reordered and recounted: {summary}.")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

It runs from any folder and changes only the text between the board markers. Read its report: a problem names the card, so fix the record or the cell by the entrypoint's rules and run it again. A board whose cells use another format, such as a different priority label, needs the patterns at the top changed to match it first.

## Mistakes that really happened

| Mistake | Fix |
| --- | --- |
| A `Finished` search crossed into the next record, gave one card's date to another and put a done card at the bottom | Split into records first, or bound every line with `(?!### KB-)` |
| A count pattern that required `tasks)` left the DONE count stale without an error | Match `tasks?` and let the rest of the header follow, then check that all six headers matched |
| A helper kept only in a scratch folder was lost when the machine restarted | Keep the method here and rewrite the script from it |
| A status changed in a record while its cell had not moved yet left the board and the records out of agreement | Change the record, the cell and the counts in one edit, then run the check |
| A quick edit of the table by hand on a large board | Rebuild and recount with the method, then run the check and the project's own board test |
