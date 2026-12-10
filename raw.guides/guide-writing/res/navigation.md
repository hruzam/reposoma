---
title: Navigation — a frontmatter map for documents not read whole
chapter-of: guide-writing
audience: agent + operator + builder
machine: both
verified: 2026-12-09
status: DRAFT — Majkee 2026-12-05 (relay-X3-tests block 75; his word in wake-X0-saddle questions §2)
---

# Navigation — read the part you need, when you need it

**When.** A document no reader needs whole: a long guide, a ledger, a flag, a history file. A short document needs
none. A STATUS that grew a history is not mapped: it is repaired under `raw.guides/status/GUIDE.md`.

**What.** One optional `nav:` list in the YAML frontmatter, one entry per section:

```yaml
nav:
  - {at: "## 1 · Look before you type", read: "before: typing into a pane"}
  - {at: "## History", read: on-order}
```

| Tag | Means |
|---|---|
| `wake` | read when you wake on this document's task |
| `before: <operation>` | read to prepare that operation; not loaded by default |
| `ask-first` | ask the operator or the document's owner before reading it, unless your task's order names it |
| `on-order` | history kept for the record; read only when an order names it |

## The layout it supports (version 1)

- **Sections are the H1 introduction and the H2 sections.** `at:` is one of those heading lines, exactly. No other
  anchor.
- **Nested content** (`###` and below) belongs to its H2 and inherits that H2's tag. Content that needs another tag
  (history, ask-first) becomes its own H2, or moves to another file.
- **No line inside a code block starts with `# ` or `## `** — the reader would take it for a section edge.
- **Each `at:` matches exactly one line.** A renamed heading with a stale `at:` is drift: fix both in one edit.

## Reading

1. **The map only, not the body:**
   `awk 'NR==1 && /^---$/ {f=1; next} f && /^---$/ {exit} f' FILE`.
2. **Select every entry that applies:** `wake` at wake, and each `before:` whose operation you are about to do. More
   than one may apply.
3. **Read each selected section, and nothing else:**

```sh
nav_read() {  # args: file, the exact at: line (an H1 or H2 heading)
  [ "$(grep -c -x -F -- "$2" "$1")" = 1 ] || { echo "STOP: anchor missing or not unique"; return 1; }
  awk -v h="$2" '$0==h {f=1; print; next} f && /^(# |## )/ {exit} f' "$1"
}
```

The section ends at the next H1 or H2. A missing or ambiguous anchor prints nothing but the STOP.

## Pointing into a section from outside

A brief, ledger or kit row that sends a reader to one passage names it in this form, where the reader sees it before
opening the file:

`<path> · ## <exact H2> · row "<bold row label>"`

The section part is any valid `at:` line: an exact H2, or the H1 for the introduction. The row part comes only where
the target is a list item; without it the reader reads the section with `nav_read`.

- **Reader:** `grep -n -F '<row label>' <path>`, then one bounded read from that line to the row's end (the next
  `- **` item, or the next H1 or H2). Reading wider after the match gives back what the locator saved.
- **Writer:** the label is a list item's bold lead (`- **label** — …`), unique within its H2. A line range may follow
  as a hint (`:69-70`), never instead of the label: lines move on the next edit. Pin a commit only for a durable
  citation.
- **Evidence** (team-X4 P1, 2026-12-08, n=1 per cell): both runtimes reached the right row in both conditions.
  Claude's tool output fell from 3,162 to 799 bytes. Codex found the row one call earlier, then read wider: 36,064
  bytes against 28,202. Receipts: nablarva `.dev/session/team-X4-geo-docs/raw/P1.claude.receipt.md`,
  `P1.codex.receipt.md`, `P1.cartan.check.md`.

## Rules

- **Optional.** Add it only where a reader would otherwise read the whole document. A section without an entry is read
  on demand, as before.
- **The tags guide reading only.** They grant nothing and lift none of the document's own rules. An explicit order in
  your task satisfies `ask-first` and `on-order`; the tags make no approval loops.
- **Counting.** A read needed for the first safe step is a prerequisite and counts in the measured wake reading. A later
  `before:` read stays required when its operation comes, and counts as that later work
  (`raw.guides/runbook/GUIDE.md`, "What the wake carries").
- **History in a wake** is one line pointing to an `on-order` section or to indexed navigation (e.g. a project's
  `docs/<slug>`), never the history itself.
- **The frontmatter law is unchanged** (`../GUIDE.md`, "Frontmatter shape"). `nav:` is an extra key.

**Example:** `raw.guides/bus/res/carriers.md` (an H1 intro + seven H2 sections; its `### The scan` belongs to §5).
