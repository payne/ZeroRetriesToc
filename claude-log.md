# Claude work log

Work done with Claude in this folder, oldest first.

## 2026-12-31: Create the table of contents program

**Request**: "Create a python program to build and update a markdown file that
is the table of contents for https://www.zeroretries.org/archive starting with
issue 0242."

**Done**
- Probed the site's undocumented archive API (`/api/v1/archive`). It rejects
  `offset` and `limit=50`; it works with `limit=12` and paging by passing
  `nextCursor` back as `cursor`.
- Created `zr_toc.py` (standard library only). Options: `-o/--output`,
  `--start`, `--newest-first`.
- Generated `TOC.md`: 32 issues, 0242 to 0273, oldest first.
- Decisions:
  - Dates and topics come from each issue's subtitle, because `post_date` is
    UTC and can fall a day later than the issue date.
  - Topics are not split into sub-bullets, because some contain commas.
  - Only text between the BEGIN/END markers is regenerated, so notes outside
    them are kept. An existing file without markers is refused.
  - Nothing is written if fetching fails.

**Checked**
- Live build succeeded with no missing issues; a rerun reported "up to date".
- A deleted entry was restored, with notes around the list kept.
- A file without markers was refused (exit 1) and left unchanged.
- Not tested: network failure, `--newest-first`, `--start`.

## 2026-12-31: Set up this log

**Request**: "Log everything done with claude in claude-log.md and always do
that for work in this folder."

**Done**
- Created `claude-log.md`, with the earlier work above filled in.
- Created `CLAUDE.md` with a standing instruction to log all work here, so
  future Claude Code sessions in this folder follow it.

**Checked**
- Confirmed both files were written. The instruction has not yet been
  exercised in a new session.
