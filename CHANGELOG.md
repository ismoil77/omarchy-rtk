# Changelog

## 3.5.2

- Kit 2.9.1: hovering a button no longer makes it look pressed for a moment.

## 3.5.1

- Kit 2.9.0: the square and the icon in the header are the same size in all my widgets, and the name stands level with the status.

## 3.5.0

- "Went past rtk": which programs the hook left alone because rtk has no filter for them, most frequent first. Names only, no arguments.
- One list at a time (Projects, Commands, Past rtk) instead of three under each other: the popup is about a third shorter. `l` switches them.
- Average time, longer output and uncounted output moved under Details.

## 3.4.10

- Kit 2.8.2: the big figure no longer touches the switch beside the name.

## 3.4.9

- Kit 2.8.1: the switch beside the name keeps its top edge.

## 3.4.8

- Kit 2.8.0.

## 3.4.7

- Kit 2.7.3: no binding loop in the header.

## 3.4.6

- Kit 2.7.1: two lines beside the big figure no longer run under the chip.

## 3.4.5

- Kit 2.7.0: no third line in the header. "saved, 14% of the tokens" stands beside the big figure, not on a third line.

## 3.4.4

- The open popup keeps its place when a label on the bar (this widget's or a neighbour's) changes
  width; kit 2.5.0.

## 3.4.3

- The header icon is as tall as the name and the big figure together, one block with them; kit 2.4.0 (checked with check-style.sh).

## 3.4.2

- The bar is as wide as its text again: the room kept for the widest figure left a gap.

## 3.4.1

- Omarchy 4.6: the bar button adds the label's width itself again, so the widget is no longer
  twice as wide; the steady width now pads only up to the widest figure.

## 3.4.0 — nothing jumps

- "Saved, 31% of the tokens" sits beside the big figure instead of under it.
- A picked project no longer turns bold, so its name does not widen and the list does not jump;
  the number of copies is a quiet note after the name.
- The period picker is one row of equal buttons.
- The bar keeps the width of its widest figure, so the popup under it does not move when the
  number gains a digit.
- The popup is the family's width (420) and its scrolled edges fade softly; kit 2.3.0.

## 3.3.3

- Permissions are changed only on the cache's own files: a regular file owned by the user with a
  single hard link. A file that is hard-linked elsewhere (its mode is shared with that other name)
  or belongs to someone else is refused, not read and not chmodded; saving replaces such a name
  with a new private file, and a hard-linked lock is not used.

## 3.3.2

- The cache is link-safe. Its folder is opened itself (never through a link), must belong to the
  user, and every file in it is reached by name relative to that open folder with `O_NOFOLLOW`:
  the path cache, the bar cache, the lock and temp files. A link is replaced or left alone, never
  followed, so nothing outside the cache can be read, overwritten or have its permissions changed.

## 3.3.1

- One run of `stats.py` is bounded however long the history is. The lists are built from the 2000
  (command, folder) pairs that saved most; at most 30 projects and 12 copies per project are
  printed, names are cut at 120 characters, and an answer over 256 kB is replaced by an error. The
  headline totals are counted over everything in one query and stay exact.
- A run is ended after 20 seconds (an alarm that stops the process, SQLite and git included).

## 3.3.0

- **First run in the widget.** With no history yet the popup says which step is missing: a link to
  rtk's install guide when rtk is not installed, or a command to try when it has not run yet.

## 3.2.1

- A landscape banner as the marketplace preview (the card crops a strip from the centre, a tall popup
  screenshot showed only its blurred top); a shorter description that says what the widget is first;
  the README shows the popup in both languages.

## 3.2.0 — family look and audit

- The family look (kit 2). The popup is built the first time it opens.
- The watcher ignored a `database` setting written with `~`, so the bar updated only every 10 minutes.
- Reading the history made SQLite create and drop `history.db-shm`/`-wal`, which the watcher took for
  rtk writing: each run caused another. Changes during the widget's own run are now ignored.
- A custom database path goes by environment (`ISMOIL_RTK_DB`), not on the command line.
- Both bars share the bar total under a lock; "All time" re-reads every 15 s while open, not 5.
- Removed unused texts and a dead branch of the header text.

## 3.1.1

- Security (marketplace review): git runs with the project folder as its working directory instead of
  `git -C <path>`, so no private project path appears on a command line other accounts can read.

## 3.1.0

- **Reads only when rtk wrote something.** The database folder is watched (rtk opens and drops
  `history.db-wal` on every write); the history is re-read at most every `interval` seconds (15) after
  a change, and every 10 minutes regardless — instead of every 30 seconds whether anything happened.
- New look from kit 1.2: the chart, the details, projects and top commands in cards; "Saved" and
  "Commands" tiles; theme colours followed live.

## 3.0.2

- **Security: the bar alone closes an old open cache.** 3.0.1 tightened a cache left readable by
  an older version only when the popup opened. Now every run does it, the bar's `stats.py bar`
  included, and leftover `paths-v6.json.*.tmp` files are made 0600 too. Reported in the
  marketplace review.
- Omarchy 4.5 bar: the icon is the button's glyph and today's number is its `labelText`.

## 3.0.1

- **Security: the cache is private.** `~/.cache/ismoil-rtk/` is now 0700 and its files 0600
  whatever the umask (it lists your project and worktree paths). A cache left open by an older
  version is tightened on load, not only on save, and a stale temp file cannot keep its old mode.
  Reported in the marketplace review.
- The readout above the chart no longer jumps between one and two lines while the pointer moves
  over the columns: the layout is measured on the longest title, not the one on show.
- A damaged cache entry (a non-numeric re-check time, an unknown kind) can no longer make the
  reader fail with "internal"; such entries are dropped.
- A database path with `#`, `?` or `%` opens (the SQLite URI is now quoted).
- A changed hook log no longer turns the whole popup into the "layout changed" error: commands
  still count and the hook figures read zero.
- Commands with no folder count in the totals but no longer show up as a blank project.
- An error code the widget does not know shows the generic error text instead of "Reading the
  database…" forever; today's number kept through a busy database is dropped after midnight.

## 3.0.0

- **English and Russian.** `language`: `auto` follows the system locale. Every word moved out of the
  code into `Strings.js`; `stats.py` now prints no words at all (kinds and error codes instead), so
  the widget translates them. Russian uses «вы», plural forms and decimal commas.
- **Readable for low vision.** Text never goes below 13 px and scales with the new `textSize`
  setting; colours used for text are held to WCAG AA on the popup background; the chart readout
  wraps instead of being cut off.
- **No more workarounds.** The popup's pieces are real components (`kit/`) instead of inline
  types reaching into the widget; `stats.py` takes `--db` and `--cache` instead of module constants,
  honours `XDG_DATA_HOME` / `XDG_CACHE_HOME`, does its DST-safe date maths in one place and groups
  rows in SQL (a long history is no slower than a short one). Dropped the special case for one
  worktree manager: any `…/worktrees/<project>/<copy>` layout is understood.
- `database` setting for a non-default `history.db`; `animations` switch.
- The count column is sized from the data (a five-digit count no longer overlaps its name).
- Renamed `Panel.qml` → `Widget.qml`; the cache moved to `~/.cache/ismoil-rtk/paths-v6.json`.
- **Project grouping no longer depends on row order.** A deleted worktree is placed by its live
  siblings in the same run; a guess made from a path's shape is never remembered; a deleted
  `.claude/worktrees/<copy>` of a live repo keeps its own name; a deleted tree under a plain folder
  is one project instead of collapsing into its parent; a slow git answer is not cached; a folder
  outside git is looked at again after a day. (Cache is now `paths-v6.json`.)
- **Errors say what is wrong:** `busy` (waits, keeps the last numbers), `schema` (rtk changed),
  `unreadable`, `nodb`, `internal` (python missing or crashed). Today's total survives a failed
  full read, and the bar no longer keeps a number from yesterday when the database goes away.
- **Keyboard:** `↑`/`↓` (or `j`/`k`) pick a project, `m` shows more of them.
- The chart's quiet and picked columns are both 3:1 graphics; a translucent popup background is
  judged over the theme's background (kit 1.1.0).
- 93 automated tests (Python, Node, Qt's own engine), CI, README in two languages.

## 2.0.0

Counts like `rtk gain` 1.0, bar total while closed, full report while open, chart by hour or day,
projects grouped by repository, theme-coloured.
