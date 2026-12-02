---
kind: cold-start-card
date: 2026-12-02
brand: claude
seat: flight (head of relay-X3-tests, claude 4983b4d5, pane %78)
project: nablarva
projects: [nablarva, ia-sync, reposoma]
root: ~/unikuklatrix/nablarva
commit: 37ef178 (core)
task: Carry the relay line (testing) on after relay-X3-tests. Refresh the roster, sequence Majkee's forks, dispatch the checklists, keep the testing line from being lost.
resume: in pane %78 Majkee runs /clear, then the new head reads this card and loads its six files one at a time
model: opus
dedicated: flight (head), MANNED with Majkee
recommend: Load one file, act on it, then load the next. Do not read the whole bed. Every claim of "solved" needs fresh evidence, never inherited text.
pointers:
  - ~/unikuklatrix/nablarva/.dev/session/relay-X3-tests/handoff/01.roster.md
  - ~/unikuklatrix/nablarva/.dev/session/relay-X3-tests/handoff/02.carriers.md
  - ~/unikuklatrix/nablarva/.dev/session/relay-X3-tests/handoff/03.forks.md
  - ~/unikuklatrix/nablarva/.dev/session/relay-X3-tests/handoff/04.tasks.md
  - ~/unikuklatrix/nablarva/.dev/session/relay-X3-tests/handoff/05.testing-line-map.md
  - ~/unikuklatrix/nablarva/.dev/session/relay-X3-tests/handoff/06.ledger-split.draft.md
  - ~/unikuklatrix/nablarva/.dev/session/relay-X.ledger.md
  - ~/unikuklatrix/nablarva/.dev/session/relay-X3-tests/raw/decision.majkee.routes.2026-11-29.md
---

# Relay line X: continuity after relay-X3-tests

The bed `relay-X3-tests` is **closed** (2026-12-02). Its after-close work ended at decision block 46. **No live bed
owns the next step**, so this card carries it, through the files above. They are written for you, the next head,
after Majkee runs `/clear`.

## How to read (Majkee's rule: one file at a time, so attention holds)

1. This card. Then **01 roster**: refresh it before anything else.
2. **02 carriers:** how to look, poke, watch, record and commit. This is the base poke and relay know-how.
3. **03 forks:** what waits for Majkee's word, with a box each.
4. **04 tasks:** one checklist per participant, in order. Nothing in it is dispatched yet.
5. **05 testing-line map:** where every piece of the testing line lives, and what is still at risk.
6. **06 ledger shape:** Majkee's original intent for the ledger (frontmatter as navigation; A open, B line property,
   C stop tag, D history), as a draft for you and Houston.

Open the ledger and the decision file only when a file sends you there. Each support file stays under 200 lines;
keep it so when you tick boxes.

**Caches help too.** These are private and on home only:
- the bed's `CACHE.*.md` (ignored by Git);
- the builders in `~/.local/share/nablarva/continuity/`.

Read them after the six files, one at a time, if a gap remains.

## The three points Majkee asked to carry (block 45)

1. **Scripts: one conclusion.** dev-cartan writes a register of every script found (the zenith crawl and the head's
   later look), with a verdict for each. eSharp then gets the final enclosure → `04.tasks.md` step 1.
2. **Debts and orphans, really solved?** audit2 checks every open ledger item and fork against today's evidence. Its
   output goes to you. Solved items move to `## Solved`; orphans go into the next scope → `04.tasks.md` step 2.
3. **The testing line must not be lost.** Two pieces are at risk: the map page that exists only on home (fork F1),
   and the test tool that is still not on `core` (fork B1) → `05.testing-line-map.md`.

## If you need more (the head's own check: what its successor may lack)

**How Majkee works with the head:**
- English is his second language. Write plain, short sentences, without ceremony.
- He prefers files over chat.
- His live word is the gavel. Record it verbatim as the next decision block before you act on it.

**Who holds context you lack:**

| Topic | Colleague |
|---|---|
| Relaytest code, the merge scripts, the `~/.remote` harvest | dev-trajectory (%107) |
| The vault operation, private-copy on its branch | dev-cartan (%102) |
| The loss map of the close | audit2 (%103) |
| Germline, instructions, deploy | the germline engineer (%70) |
| The shared engine and Majkee's HELP | harness-claude (%112) |
| Hosts | codex-rag (%114) |
| Commits | the controller (%59) |

Their seats may have been cleared, so ask them to read their own returns in `relay-X3-tests/_bus/`.

**Chronology:** the `in_flight` lines of `relay-X3-tests/STATUS.md`, newest on top, one per step.

**Last resort, the old head's transcript:**
`~/.claude/projects/-home-hruzam-unikuklatrix-nablarva/4983b4d5-b039-4df6-b99f-43fce35c7d47.jsonl`. It is large. Grep it for a
keyword; never read it whole. `/session-resume` helps.

## First step

Refresh `01.roster.md` with pane-look. Then sit with Majkee:
- tick who is free for what;
- sequence `03.forks.md`;
- start `04.tasks.md` step 0.

## One lesson from this bed

Check before you write a fact into a task. On its last day this bed:
- copied a count it had not made ("20 runs", really 18);
- quoted an out-of-date guide as policy (the timers);
- typed three private names from an `ls` into public drafts.

The scans and the dev seats caught every one. Do not rely on being caught.

## Hygiene debts left

- **Arriving after the last commit:** RETURN 81's addendum (office), RETURN 82 (the final harvest) and any receipt
  blocks. Commit them through the controller (`04.tasks.md`, step 0).
- **The ledger is 252 lines,** over the 200-line rule. `06.ledger-split.draft.md` is the way out.
- **The offline test loop** ran as the old head's background shell and ends with it. Restart it by hand if needed
  (`05.testing-line-map.md`).

## prompt-0

###### prompt

```text
You are @Flight, MANNED with Majkee, head for the relay line (nablarva) after the closed bed relay-X3-tests.
Read ~/reposoma/_cold-start/card/CS.relay-x-continuity.2026-12-02.md, then its six files under
~/unikuklatrix/nablarva/.dev/session/relay-X3-tests/handoff/, one at a time. Act on each before you load the next.
First: refresh 01.roster.md with pane-look. Then, with Majkee: tick who is free, sequence 03.forks.md, and start
04.tasks.md step 0. Dispatch one POINT per task (02.carriers.md). Every "solved" needs fresh evidence.
```
