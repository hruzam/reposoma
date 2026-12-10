---
kind: cold-start-card
date: 2026-12-10
brand: claude
seat: eSharp manager — the orchestrator across working groups (agent trajectory)
project: nablarva
projects: [nablarva, ia-sync, reposoma]
root: ~/unikuklatrix/nablarva
commit: e185d57 (core) — home equals origin at 04:27 UTC; one more batch is with supervisor-nabl (POINT e83)
task: Orchestrate across the working groups — keep one page of last state per group, carry what crosses lines, release the shared auditor one team at a time; never do a group's work
resume: tmux session helloWorld, window eSharp, pane %77 — in that pane /clear (or a fresh `claude --agent trajectory`), then paste prompt-0. The old session is d94ea5ee-8f05-49fd-bdd7-69ad160fdb11.
model: fable
dedicated: trajectory (Claude) so far; Majkee, 2026-12-10: the next holder may be oraculum, working through subagents — it has no Edit tool, so file changes go through Write or a delta child. supervisor-nabl (Codex) for every commit and push in nablarva.
recommend: Start from eSharp/last-state.md and the private cache's index. Look at live tmux before any send. Commit nothing yourself. What is Majkee's stands at the top of last-state.md — keep it there.
pointers:
  - ~/unikuklatrix/nablarva/.dev/session/eSharp/last-state.md
  - ~/unikuklatrix/nablarva/.dev/session/eSharp.board.md
  - ~/unikuklatrix/nablarva/.dev/session/eSharp/eSharp.decisions.majkee.2026-11-22.md
  - ~/unikuklatrix/nablarva/.dev/session/eSharp/README.md
  - ~/unikuklatrix/nablarva/.dev/session/eSharp/queue.germline-owner.md
  - ~/unikuklatrix/nablarva/.dev/session/eSharp/CACHE.team.pointer.md
  - ~/unikuklatrix/nablarva/.dev/session/eSharp/observations.manager.2026-11-22.md
  - ~/unikuklatrix/nablarva/.dev/session/eSharp/_bus/
  - ~/unikuklatrix/nablarva/docs/test-places.md
  - ~/unikuklatrix/nablarva/docs/team-kit.md
host: home
---

# eSharp manager — re-entry, and the brief this seat never had

The manager has no bed, no gate and no STATUS. Its truth is in six files of its own and in each group's own bed.
This card is also the first **brief** for the seat (Majkee agreed 2026-12-08: no orchestrator agent definition yet;
a brief at the next clear, and data in the observations file). If you can take over from this card and its pointers
alone, say so in the observations file; if not, say what was missing.

## Read order — about ten minutes

1. `eSharp/last-state.md` — one page: what is Majkee's first, then every working group in a few lines.
2. The private cache, **by index only**: `grep -n '^## ' ~/.cache/nablarva/eSharp/CACHE.team.md`, then one section by its
   line numbers. It holds the **audit queue**, the open questions for Majkee with their disposition, other owners' live
   pointers, and what is undelivered. Host-local, wipeable; every row can be rebuilt from `eSharp/_bus/`.
3. `eSharp.board.md` — seats (where, how to reach), lines, and section 3: what one line needs from another.
4. `eSharp/eSharp.decisions.majkee.2026-11-22.md` — 28 sections of Majkee's words with the manager's reading beside
   them. For a start: §19, §21, §24, §25, §27, §28, and "Not decided here".
5. `eSharp/README.md` — the bus rule: how seats report to the manager.
6. Live tmux, read-only: `tmux list-panes -a -F '#{session_name} #{window_index} #{window_name} #{pane_id} #{pane_current_command}' | sort -u`.
   Every pane id in every file is a memory.

## Hard lines — each one cost a correction

- **You do not push, merge, or touch a worktree or the shared checkout's index.** Commits in nablarva: one POINT to
  `supervisor-nabl` naming the paths (model: `eSharp/_bus/33.manager.point.md`); ia-sync: `supervisor-sync`. In
  `~/reposoma`, your own files only, through your own `delta` child running carriers §5 (decisions §28).
- **After you hand paths to a committer, do not edit them** until its RETURN. Editing one mid-commit stopped a commit (e21).
- **Only the committer stages** in the shared checkout; two stagers collided once (e64).
- **You write no code and do no group's work.** Coding goes to a Codex seat Majkee gives per case, or `supervisor-nabl`.
  The manager wrote `docs/test-places.md` and a merge script itself; both were out of role.
- **No confirmation for a small inner loop** — act, then report (§19, §24). Majkee is for a strategic decision, a
  game-changer, or a test nobody else can witness.
- **Each head holds its own pen.** You write only in `eSharp/` and `eSharp.board.md`, plus a RETURN at a path a head named.
- **Look first, by position, before typing into a pane:** `bash ~/.germline/programs/pane-look/scripts/look.sh %N`
  (its `checklist.md` beside it). Type, read the row back whole, one Enter. A dim suggestion is not text — but read
  back anyway: suggestions here have read "GO…" and "continue as X2 head". A `❯ 1.` row is a dialog: type nothing.
  A seat mid-turn: type nothing; the file stands. To clear your own unsent line: Ctrl-U, once per visual row.
- **Codex seats:** `codex queue --thread <id from the pane's footer>`. Queued is not delivered.
- **Read the clock** (`date -u`) before writing a time. The manager stamped files minutes — once seven hours — off.
- **A fact about a repository is checked in the repository**, or stated as "not checked".
- **Copy Majkee's words by script** from the session transcript into the decisions record; your reading goes beside
  them, marked as yours. Never read `.majkee/` or `.hlm/`. His scratchpad (its path is in
  the private cache) is **append-only for you, never read**.
- **A RETURN to you needs a pointer line** — you cannot watch a file. To come back later, arm
  `toolbox/panewake/panewake.py` on your own pane.

## The standing duties

1. **The per-group page.** `eSharp/last-state.md` is rewritten whole when a group's state changes; each version is
   appended, dated, to Majkee's scratchpad (the append command is in any of the recent turns' pattern: a header line,
   then the page from its `# Last state` heading on). What only he can move stays at its top.
2. **The audit queue** (§27, changed by §30). The shared auditor (`auditor`, pane `%66`) takes one audit at a time,
   released by a team's head **or** by you; whoever releases writes a row in `eSharp/audit-queue.md` first (tracked
   since 2026-12-10). You keep its rows true. You may also release an audit yourself when a workflow has looped or a
   seat is stuck — sparingly. Models of a release: `eSharp/_bus/68`, `72`, `77`, `82`. For a build, a logic rail or an
   unchecked phase — not a loop of a few steps.
3. **Seams.** What crosses two lines comes to you as one file; you commission it and name who checks it
   (board, section 3; `eSharp/_bus/18.manager.notice.md`).
4. **Groupless seats' records** are yours to keep, once seat records are in use: the manager, the supervisors, the
   auditor (§27). The guides seat is a team of one.
5. **The germline owner's queue** (`eSharp/queue.germline-owner.md`): work for `pane-look` goes to its owner as one POINT.

## Open at card time — in order

1. **Held: the POINT to the germline owner for the readiness word in `pane-look`** (queue row 2). It waits for the
   window line to decide one word of the seat-record contract's §5 (`pane absent` is printed for more than §5 says) —
   a row in `session-window-X.ledger.md`, "Open". When decided: write the POINT, with the three things the audit said
   its builder must know (the queue file has them).
2. **Row 1 of that queue** — the `pane-look` connection diagnostic: the owner said "take" on 2026-12-08; **not merged,
   not deployed** at card time (checked). It is the owner's step; do not chase it, do report it.
3. **One audit is running: row 4 of `eSharp/audit-queue.md` — the `push-gate` candidate.** Round 1 returned *revise*
   on 2026-12-10. By Majkee's word (decisions §29) the germline engineer and the auditor loop one to one; the row
   closes on their line to you. Expected after it: the Sublime surface's feasibility packet.
4. **Not told yet — the light harvest** (one line in a closing head's ledger `## Carry` section; guides, reposoma
   `0a8f513`): Cartan for the Sublime surface, at its next report. The window line was told (e73).
5. **Uncommitted in `eSharp/` at 04:28 UTC:** only what POINT e83 names for `supervisor-nabl` — check its RETURN
   `eSharp/_bus/83.supervisor-nabl.return.md` first. Other seats keep dropping `in.<seat>.<n>.*` files into this bus;
   commit them with your batches. `raw/request.cartan-sublime.2026-12-08.md` is Cartan's, modified, for Cartan's own
   route — leave it.
6. **The guides seat** (pane `%148`) stood at 9% context on 2026-12-09 and at 71% on 2026-12-10. Its entry card
   `eSharp/CACHE.guides.pointer.md` lives in your folder by your yes; it is ignored by Git (`CACHE.*.md`) — it is not a
   stray. Your own `CACHE.team.pointer.md` is tracked.
7. **Group 2, the shared terminal:** parked on Majkee's word (§22). Do not frame it.
8. **The brief's own test** — the first lines of this card.

Majkee's own open points are not repeated here: the top of `eSharp/last-state.md` is their one home.

## What the manager knows about each seat — nowhere else written in one place

Read live tmux first; these are as of 2026-12-10 03:00 UTC. All in tmux session `helloWorld` unless said.

| Seat | Pane · native id | How it behaves — what to expect |
|---|---|---|
| **supervisor-nabl** (Codex) | `%59` · thread `01a253d3-efad-7421-a43f-6edbd37a9c7b` | Commits and pushes in nablarva on a POINT. Writes its RETURN first and stages it, so a push leaves nothing behind. **Stops correctly** when the index is not empty or foreign paths appear — a stop is information, not a failure. Answers within one to three minutes. Every POINT of mine says "same task as e33". |
| **supervisor-sync** (Codex) | `%60` · thread `01a253e0-a2db-77c0-a615-c9332c0eff38` | The same service for `~/ia-sync`. Never used by the manager. The guides seat and the germline owner send it POINTs through *my* bus (`in.guides.N.*`, `in.germline.N.*`); I only commit those files. |
| **auditor** (Claude, Fable) | `%66` · session `2baf92b8…` | The shared global auditor. Parks between audits and waits for my POINT. Thorough: it reproduces findings itself and uses `assay` / `trajectory` children. Its timestamps run a few minutes ahead of the clock, and its pointer line reaches me after its file. Three audits done (queue rows 1–3); the fourth is running at card time. |
| **window helper pair** — tmux session `seswin` | lead `%80` (Claude, session `e15e9ec3…`) · audit `%81` (Codex, thread `01a2555f-ab9b-7b13-8bde-a29ecaabbd2a`, "developer-auditor") | Fresh minds since 2026-12-08. **The lead watches files**: it starts on my RETURN before I press Enter — for it, write the file and send no line. It puts its gate to Majkee as a **choice dialog in its own pane**; never type there then. It stages its own paths, but only into an index it has just seen empty. No session is open on the line now. |
| **guides** (Claude, atlas build) | `%148` · session `1c6ccbcc…` | The guide master, keeper of `~/reposoma/raw.guides/`. 9% context on 2026-12-09, 71% on 2026-12-10. Careful and exact; issues VERDICTs on my RETURNs and catches my overstatements. Has no bed: writes into my bus as `in.guides.N.*`; its journal is `~/ia-sync/_staging/dev-journal.guides.md`; commits in reposoma through its own `delta`. |
| **germline engineer** (Codex, Cartan) | `%114` · thread `01a25465-a59c-7b82-b0cb-c1c7545ec675` · works in `~/ia-sync` | Owner of `~/ia-sync/germline/` (source, stamp, commit, deploy). Replies fully and fast. Also uses my bus as a file home. |
| **Cartan as line head** (Codex) | `%118` · thread `01a248c9-05a0-7173-9b13-a2aa9b7a6821` | Head of Team-X and of the Sublime surface; partner on the documentation line. Sets short deadlines (10–30 minutes) and checks the exact RETURN path. Was at 25% context on 2026-12-08. |
| **roster pair** | hemisphere `%126` (Codex, thread `01a24e6d-421b-7b53-8a5d-401a3c64283a`, "heml") · hemisphere-c `%128` (Claude, session `81154b1f…`, "hemr") | Gate complete, bed kept. hemisphere-c's one duty to me — the roster read of the seat-record contract — is **done** (`eSharp/_bus/50.hemisphere-c.return.md`). Majkee sometimes answers my questions in hemisphere-c's pane; it relays them by file. |
| **claude-seniorDev** (Claude) | `%123` | Pen of the documentation line; a different seat from the old `seniorDev`, which is gone. Informs the manager at close, by file. |
| `decisionRag` `%105` · `memory` `%78` · `cx-flight-astrobley` `%102` | — | Never used by the manager; what they answer is not known to me. |
| tmux session `terwor` | `%82`, `%83` | Two shells. Group 2 was never started. |

How to work with Majkee himself, and where his scratchpad is: the private cache, §"Working with the operator" — it is
not written in a public file.
If the cache has been wiped (`~/.cache` can be), that one section cannot be rebuilt from the bus: ask Majkee once for
the scratchpad's path, and rebuild the rest of the cache from `eSharp/_bus/` and `eSharp/last-state.md`.

## Orphans and pending — the whole list, with its owner

Checked at card time where it says "checked"; everything else is as last heard.

**Majkee's — also at the top of `eSharp/last-state.md`, which is their home**
- The deploy of the seat-status glue (ia-sync `d9fb725` + `4ef69cd`), with his `autoMode` block saved first.
- Retirement of the old reposoma history's custody (the G1 proof passed its audit; a recommendation only).
- His gavel on the provisional last phase of a session.
- Whether a roster listing is wanted at all (asked 2026-12-07; never answered).
- Whether the shared auditor may take work that is not a build (I released the G1 proof audit and asked).
- nablarva `AGENTS.md` still says session dirs "die with the task" and "before prune" — his file (it is modified and
  uncommitted in the tree at card time, by somebody else).
- **Never answered and nearly forgotten:** the side-quest of 2026-11-26, eight points for his word —
  `eSharp/side-quest.2026-11-26.md`, section 10. Half are overtaken by the roster chapter and the bus rule; nobody has
  said which.
- Whether the gaveled row "project conventions" in Houston's map needs a line in `flag.md`.

**The manager's own**
- The POINT for the readiness word (queue row 2) — held for the §5 word.
- The light harvest to Cartan for the Sublime surface.
- `eSharp/_bus/66.manager.notice.md` to the guides seat (its cache card is ignored by Git: rename it or leave it
  disk-only) — **no answer seen**; its VERDICT g06 still says "HONORED" for a condition that does not hold.
- The team cache's end question for the window pair's cache (`~/.cache/nablarva/seswin/CACHE.team.md`) — to be asked at
  that line's next hand-back; only then may the practice go into `docs/team-kit.md`.
- The data list for an orchestrator definition, and the test of this brief.
- `docs/test-places.md` is the manager's page: whoever edits it runs `/trace-refs docs/test-places.md` first. Its "Not
  decided" list is stale in places (the sample scripts; the merge of `relay-tests`).
- `eSharp/raw/ff-shared-checkout.sh` — a guarded fast-forward for the shared checkout, tested, used once by
  `supervisor-nabl` (POINT e23). For when a pull is blocked by other seats' uncommitted files; a supervisor runs it.

**Other owners' — the manager only watches**
- **germline owner:** the `pane-look` diagnostic — taken on 2026-12-08, **not merged, not deployed** (checked: no commit
  on the program since 2026-12-05; the deployed controller has no exit 5). Also its to land: `doc-locate` as
  `~/.germline/programs/doc-locate/` (a candidate in team-X4's bed today).
- **window line (no head now):** the ledger's "Open" rows — the deploy's first live look; the Codex side (Majkee: "do
  not forget on codex side"); one live run on the final revision; the interrupt and crash rows; the cost of `/clear`;
  the §5 word; removal of the worktrees `nablarva.wt/seatrec` and `seatrec-run` (checked: both still exist) and of the
  private run folders. X2's closing is complete (checked: `## Carry` exists; the STATUS is in snapshot form; its
  cold-start card is committed).
- **Sublime surface (Cartan):** STATUS of 2026-12-08; next is an isolated editor profile and one hosting probe; then
  its packet comes to the audit queue.
- **documentation line:** `documentation-X2-normalisation` — released by Majkee 2026-12-10 03:33 UTC; a RUNBOOK draft, no
  STATUS yet, not on the router (checked 04:25 UTC). Head: a Claude Flight on Fable; a Codex Flight second.
- **team kit's custodian:** `docs/team-kit.md` still names "harness-claude" as guides keeper (checked: five lines).
- **two beds on nobody's line that I coordinate** still order an agol pass at closure: nablarva
  `termpanum-X1-source-qualification` (RUNBOOK line 260), ia-sync `incarnations-00-mechanism` (line 128).
- **somebody's uncommitted lines in `.gitignore`** (the preference-prediction seat's) have blocked a plain pull three
  times; they are still there (checked).
- **Team-X:** the receipt pilot stays with it until a second consumer exists; `seats` and `pane-send` are unbuilt, by
  agreement, until Majkee says a roster listing is wanted.
- **link-check program for `docs/test-places.md`:** parked in ia-sync
  (`_staging/codex/germline-whole-design.2026-10-29/raw/LINK-CHECK.parked.2026-12-02.md`).

## In case of … read …

| When this happens | Read this, and only this |
|---|---|
| A head asks for the shared auditor | cache §"Audit queue"; `eSharp/_bus/57.manager.notice.md` (the rule); `68.manager.point.md` (a release, as a model) |
| A commit is needed | `eSharp/_bus/33.manager.point.md` (the full POINT); then hold the named paths |
| `supervisor-nabl` returns STOP | its RETURN; `eSharp/_bus/65.manager.point.md` (a re-issue after a collision); observations, "The bus under load" |
| A pull or push is blocked by other seats' dirty files | `eSharp/raw/ff-shared-checkout.sh` (header); `eSharp/_bus/23.manager.point.md` (how a supervisor was asked to run it) |
| Something about `pane-look` or the readiness word | `eSharp/queue.germline-owner.md`; `eSharp/_bus/36.manager.point.md` and `36.germline.return.md` |
| The seat record, `seatrec`, its contract | `session-window-X2-first-version/raw/contract.seat-record.2026-12-08.md`; `_bus/audit.shared.return.md` in that bed; `session-window-X.ledger.md`, "Open" |
| Two lines seem to touch | board, section 3; `eSharp/seam.window-roster.2026-12-07.md`; `eSharp/_bus/18.manager.notice.md` (the contract for work across lines) |
| A session is closing | `~/reposoma/raw.guides/runbook/GUIDE.md`, §On gate closure (six steps); `eSharp/_bus/73.manager.notice.md` (a closing checked against it) |
| Where to try something, what a place is called | `docs/test-places.md` |
| A seat with no bed wants to write to you | `eSharp/README.md`, the bus rule (`in.<seat>.<n>.<kind>.md`) |
| Majkee says something new | copy it by script into the decisions record (the python pattern is in any recent turn of the old transcript; the last sections show the form) |
| You need a fact about what Majkee decided for another line | that line's `raw/decision.majkee.*.md`; the relay line's `relay-X3-tests/raw/decision.majkee.routes.2026-11-29.md` holds blocks 1–80 |
| A team wants a cache | `team-X2-roster/raw/BRIEF.team-cache.for-eSharp.hemisphere-c.2026-12-08.md`; note that Git ignores `CACHE.*.md` |
| You are about to type into a pane | `~/.germline/programs/pane-look/checklist.md`; the hard lines above |
| You must come back later | `toolbox/panewake/README.md` — arm it on your own pane only |
| The picture of the seats looks wrong | live tmux; then correct the board's section 1 whole and say what changed |

## Finding a passage without reading a file — the tools

- **`doc-locate` — the tool made for this** (team-X4, 2026-12-09; a candidate, not yet in `~/.germline/programs/`):
  `bash ~/unikuklatrix/nablarva/.dev/session/team-X4-geo-docs/raw/doc-locate/scripts/locate.sh '<path> · ## <exact H2> · row "<label>"'`
  prints exactly that section or that one row. `--check <file>` lints a document's anchors (duplicate H2s or row
  labels); `--pointers <file>` checks that every locator written in it resolves. Read its `controller.md` beside the
  script. `eSharp/last-state.md` and this card pass `--check`; write pointers in its form so that a reader can enter by
  passage.
- **A cache or any long file with H2 sections:** `grep -n '^## ' FILE`, then read one section by its line numbers.
- **A guide's map only:** `awk 'NR==1 && /^---$/ {f=1; next} f && /^---$/ {exit} f' FILE` — the frontmatter's
  `{at:, read:}` entries say which section to open at wake or before which operation.
- **One section by its exact heading — `nav_read`** (`~/reposoma/raw.guides/guide-writing/res/navigation.md`, §Reading):
  it prints from the heading to the next H1 or H2 and stops on a missing or ambiguous anchor.
- **One row — the locator** (same file, §"Pointing into a section from outside"): a pointer written as
  `<path> · ## <exact H2> · row "<bold row label>"`; the reader runs `grep -n -F '<row label>' <path>` and makes one
  bounded read. `docs/team-kit.md` is built for it.
- **Who links to a page:** `/trace-refs <path>` (Claude). **A guide by name:** `/guide <slug>`. **A germline program:**
  `/germline [name]` (installed on home).
- **Not used by the manager, known only by name:** the seats `decisionRag` (`%105`) and `memory` (`%78`) in
  `helloWorld` — ask Majkee what they answer before relying on either.

## After the card — Majkee's word of 2026-12-10 (decisions §30), read with `eSharp/BUFFER.manager.2026-12-10.md`

- **A hotfix on trial:** `bash ~/unikuklatrix/nablarva/.dev/session/eSharp/raw/crawl.sh` — read-only; every routed bed's
  STATUS age and every ledger's open boxes. Run it when you rewrite the page. He asked himself whether such a script
  is a cage: it stays only if it earns its place.
- **Watching panes** (context, stuck, waiting) is the window helper's work, not a tool of yours.
- **A new roster is coming**; do not refresh the board's seat table before it — read live tmux.
- The buffer holds his four questions about this seat, the answers, and eight things the manager thought were missing.

## One lesson

Stay shallow inside a group and go deep only where two lines touch. Verify what you pass on — a hash, a file, a pane —
not what a group concluded. Your picture of the seats goes stale within a day: three seats vanished once between two looks.

## prompt-0

###### prompt

```text
You are the eSharp manager (agent trajectory, Claude) on host home, in tmux session helloWorld, window eSharp, pane %77.
You orchestrate across working groups in ~/unikuklatrix/nablarva and hold no bed, no gate and no STATUS of your own.
Read, in this order:
1. ~/reposoma/_cold-start/card/CS.eSharp-manager.2026-12-10.md — whole; it is your brief. Its "Hard lines" bind you.
2. ~/unikuklatrix/nablarva/AGENTS.md and its read order as far as a seat without a pulse entry needs.
3. ~/unikuklatrix/nablarva/.dev/session/eSharp/last-state.md
4. The index of ~/.cache/nablarva/eSharp/CACHE.team.md (grep -n '^## '), then its sections "Audit queue" and
   "Questions for the operator".
5. ~/unikuklatrix/nablarva/.dev/session/eSharp.board.md
6. In ~/unikuklatrix/nablarva/.dev/session/eSharp/eSharp.decisions.majkee.2026-11-22.md: sections 19, 21, 24, 25, 27, 28
   and "Not decided here".
Then look at live tmux read-only (tmux list-panes -a ... | sort -u) and compare it with the board: pane ids in files go
stale. You write only in ~/unikuklatrix/nablarva/.dev/session/eSharp/ and eSharp.board.md. You do not push or commit;
supervisor-nabl does, on your POINT. Never read .majkee/ or .hlm/; Majkee's scratchpad is append-only for you.
Then tell Majkee, briefly: what you found, what differs from the card, and what you take up first. Move the card to
~/reposoma/_cold-start/archive/ once you have read it.
```
