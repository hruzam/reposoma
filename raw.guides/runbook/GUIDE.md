---
title: RUNBOOK builder — the session launcher
scope: runbook
audience: agent + operator + builder
machine: both
verified: 2026-12-08
---

# RUNBOOK builder — the session launcher

`what: the canonical shape of RUNBOOK.md, and the rule that delimits a session.`
`scope: STYLE + LAW only — vendor agnostic. Any brand authors and reads this shape.`
`companions: raw.guides/status/GUIDE.md (the position) · raw.guides/PAD/GUIDE.md (human sittings)`
`· raw.guides/bus/GUIDE.md (multi-seat exchange)`
`extends: res/token-economy.md (delegation shape · spend record) · res/cross-vendor-seat.md (instrument tuple · tunnel handle · enable layers) — both DRAFT, awaiting majkee gavel, 2026-09-03`
`extends: res/research.md (big-scope research gate — nablarva) · res/csharp-head-protocol.md (the cSharp protocol — head posture · transfer ritual · letter to successors) — both GAVELED by majkee 2026-09-03, protocol framing + successors letter 2026-09-04 (sessions fc-sync.oraculum.reverse-tunnel.cSharp · roster-reform-01-triad)`
`boundary: Sella governs primitive-BUILDING; this canon governs session SHAPE — different objects, neither wins; temple/precedence.md orders cross-domain collisions (0013, 2026-09-03)`
`revised: 2026-08-27 after triangulated audit (Fable · Janus · @Cartan/Codex) — HANDOFF name`
`retired before first use; STATUS.md carries the position. Authority model per majkee's gavel:`
`two files are allowed, two authorities are not.`

## Manifest

- `res/cross-vendor-seat.md` · chapter · DRAFT — cross-vendor seat instrument, tunnel handle, and enable layers
- `res/csharp-head-protocol.md` · chapter · GAVELED 2026-09-04 — cSharp protocol: head posture, transfer ritual, and letter to successors
- `res/help-tree.md` · chapter · [DRAFT — pending majkee's gavel, 2026-09-17] — in-TUI browsable help tree for session/runbook.py (`?` key), converged from the agentive-help phone-lookup pattern
- `res/fanout-turns.md` · chapter · GAVELED 2026-09-05 — full-session fan-out, coordination join, and cold recovery
- `res/presence-board.md` · chapter · GAVELED 2026-09-09 — advisory cross-session attachment records and detach boundary
- `res/research.md` · chapter · GAVELED 2026-09-03 — big-scope pre-RUNBOOK research gate
- `res/roster.md` · chapter · RELEASED 2026-12-07 — Majkee; task-shaped seat composition, routing, grants, and checks
- `res/token-economy.md` · chapter · DRAFT — delegation shape and spend record
- `ast/` · static copy assets — `RUNBOOK.template.txt`; inert authoring source, never a session bed
- `raw/` · collected runbook substrate reached only by explicit path; not served by the resolver

## What a RUNBOOK is

**`RUNBOOK.md` is the session launcher** — what the gate is, who is working, and what each seat
is told. It is read once at start and rarely again.

It is not a plan, not a log, and not a state file. Everything the RUNBOOK says stays true for
the whole session. The moment a file needs updating as work proceeds, it is `STATUS.md`, not a
RUNBOOK. For the same reason the RUNBOOK carries **no `state:` field** — a mutable field in a
read-once file is a second state surface. Lifecycle is positional: outside an owning session
folder = inert authoring material, in the session folder and routed from the project's `pulse.md`
= live, taken off the router = closed (the folder itself stays — §On gate closure). The live
position lives in `STATUS.md` alone.

## The rule that delimits a session

> **One session = one gate.**

The gate is the single condition that closes the session. When it is met, the session dies and
its folder is retired — taken off the `pulse.md` router and kept where it is, in Git; not deleted,
untracked or ignored. If a scope has no gate, it is a **task inside** a session, not a session.

If the gate *changes* mid-flight: the session dies and a numbered sibling opens with the new
gate. Same law — a session never mutates its own gate.

Naming — siblings, never nesting:

```
<program>-<NN>-<phase>/
```

`<program>` groups related sessions and *is* the wrapper — no wrapper folder. `<NN>` is order.
`<phase>` names the gate.

`<NN>` is the order token **in the form the line already uses** — it is not always two digits.
**Respect an existing branch assignation.** When the line (the worktree branch of the program)
already carries a line or generation letter, every later chapter keeps it and takes the next
free number: with `relay-X0-carryover` and `relay-X1-probes` taken, the next chapters are
`relay-X2-…`, `relay-X3-…` — never `relay-01-…`, `relay-02-…` or a restart at `-00-`.
A name reserved earlier in the plain form is renumbered the same way before it opens.
Before naming or reserving a chapter, read the line's existing slugs, its ledger if it has one,
and the project's locks. *(majkee 2026-11-23)*

```
checkout-01-cart          gate: cart passes acceptance
checkout-02-payment       gate: payment methods pass acceptance
checkout-03-shipment      gate: shipment methods pass acceptance
```

**Test before opening a folder:** write the `gate:` line. If you cannot, the session is not
delimited yet, and no amount of structure will fix that later.

## The golden rule — before any build

> **Reinventing the wheel? Isn't it already part of the harness by vendor, or a smart lifehack?**

Binding on every mechanism a session proposes, and blind to domain — paid client work and
personal projects follow the same law. Check the native surface first (`/help`, changelog,
existing shims/skills/applications); build only the delta; name the future native change that
would retire it.

At small scale this rule is a check inside authoring — the first RUNBOOK of a toolbox applies it
inline, and no research session exists for it. At BIG scale — a complex application, a large
task-group, a standalone system — the rule becomes a gate of its own **before any RUNBOOK
exists**: a research session in whose verdict is *worth reinventing, or not*. Wiring,
bounds, and the three checks: `res/research.md`.

## One authority — the seam with pulse.md

The project's `pulse.md` is a bounded **router**: active session slug, gate, and the exact
STATUS path. It carries no next action and no session narrative. `STATUS.md` is the **sole
doing-state for its gate**. (majkee gavel 2026-08-27; amends the prior "pulse = the only
doing-state" reading of flag L9.)

The seam test, mechanical, thirty seconds:

> **Would this line still be true and useful after the gate closes?** → it belongs in `flag.md`
> or `pulse.md`. **Does it die with the gate?** → it belongs in `STATUS.md`.

Why this is law and not preference: the live Termbrana bed carried three files each claiming
the next action (`status.md` 08-15, `pulse.md` 08-24, a CS card 08-24) — a fresh agent needed
undocumented precedence knowledge to resume. File count is the symptom; **duplicated authority
is the cause.**

## Authored where it lives

```
<project>/<session-root>/<program>-<NN>-<phase>/RUNBOOK.md    where it LIVES
```

An actual RUNBOOK is authored only in the owning project's declared session root. Temple carries
the doctrine and an inert copy source at `ast/RUNBOOK.template.txt`; it does not own sessions,
draft session beds, or project process state. Copy the asset into the new session folder, then
fill it there. Process state — position, bus, pads, evidence — stays with the project.

Legacy material elsewhere in reposoma is historical substrate, not an authoring target, template
registry, or exception to this rule.

## Structure

For a copy-ready skeleton, use `ast/RUNBOOK.template.txt`. The structure below remains the law;
the asset is only a convenience and must change with this section when their shapes diverge.

**Front-matter**

```yaml
goal:            # the point we meet at the end of the process
gate:            # the ONE condition that closes this session — STATUS.md carries it verbatim
participant_1:   # [agent-name, {brand, model, effort}, host]
participant_2:   # …one per seat, in order. Include the human when a PAD needs their hands.
```

Participant seat names are unique within one RUNBOOK; two incarnations of one agent are two
seats, and BUS filenames use the declared seat name.

Only the declared `status_owner` replaces STATUS; a verifier or witness attests the observed
effect in VERDICT `status_rewritten:` and does not rewrite STATUS unless it is also the
`status_owner`.

No `state:` field — see above. No mutable field of any kind belongs in this file.

A multi-session arc's head seat may carry a `head_note:` naming its **protocol** — the head
posture the arc runs under. Today exactly one is gaveled: the cSharp protocol (authors the
RUNBOOK and stays as navigator/status_owner): `res/csharp-head-protocol.md`. A protocol is
named for the posture, never for the seat that fills it; siblings open by promotion, never by
design.

A cSharp coordinating independent full CLI sessions in one decision uses
`res/fanout-turns.md`; ordinary in-window subagent delegation remains governed by
`res/token-economy.md`.

Before choosing or linking living seats, read `res/roster.md`; it points to the task's
actual grants and carrier rules rather than replacing them.

**`prompt-0`, `prompt-<N>`**

- `0` — the master prompt. The seat that owns the session.
- `N` — one per additional seat. Each agent reads its own numbered part plus the shared rules.

**What the wake carries** *(majkee 2026-12-05)*. A seat's prompt + the shared rules + STATUS carry what it needs for
its first safe step: who it is, what is live, what it must never do, and the step itself. Everything else is reached
by a pointer tied to an operation, "read X before Y", and is not loaded by default (read tags:
`raw.guides/guide-writing/res/navigation.md`). A read needed for the first safe step is a prerequisite and counts in
the measured wake reading; a later operation's read stays required and counts as that later work. History enters
a wake as one line pointing to indexed navigation (e.g. a project's `docs/<slug>`), never as the history itself. A
measured size is a **check, not a cage**: nablarva's wake test (2026-12) measures against about 5,000 tokens of project
reading, a local example to measure against, never a rule.

Every prompt is copy-pasteable: **absolute paths, no assumed working directory.** When two
seats run from different roots this is not optional — a relative path silently resolves against
the wrong tree.

**Known constraints and destructive holds.** Constraints known *at authoring time* — ownership
boundaries, forbidden operations, cross-session holds — live here, in the RUNBOOK, because they
are fixed. Constraints *discovered mid-session* land in `STATUS.md` under `holds:` (see the
STATUS GUIDE) — a read-once file cannot carry what is learned after the first read.

**`references`** — point, do not copy. Canon lives with the project; a RUNBOOK that reproduces
canon has forked it.

**`observations_read`** — the reader clause of `.dev/observations/` (gaveled 2026-10-07, pairs
with §On gate closure). Before authoring, the head runs `ls <project>/.dev/observations/<program>*`
— the slug law makes the predecessor line greppable — reads what it finds, and the RUNBOOK carries
`observations_read: [<files>]` or `observations_read: none exist`. A RUNBOOK without the line is
not parkable. The reader is the next head on the same program line, at authoring: the only moment
a session's lesson can still change behaviour. Other readers follow pointers that already exist
(cold-start card · closing receipt · a guide being forged); none are obliged.

**No journal.** History lives in git. Doing-state lives in `STATUS.md`. A per-session journal
is a third log competing with both.

## The session file set

```
<program>-<NN>-<phase>/
    RUNBOOK.md            fixed    — the instruction (this guide)
    STATUS.md             present  — the position   (raw.guides/status/GUIDE.md)
    dock.md               scratch  — operator handwriting; uncanonical, disposable
                                     (deleted outright, never retired), never citable
                                     as truth (flag L9). STATUS never points into dock.
    pad.<N>-<scope>.md    live     — human sittings  (raw.guides/PAD/GUIDE.md)
    _bus/                 past     — the exchange    (raw.guides/bus/GUIDE.md);
                                     only when ≥2 seats
../GLOSS.<slug>.md        across   — the why (operator learning, session ROOT, not the bed)
                                     (raw.guides/gloss/GUIDE.md)
```

Only `RUNBOOK.md` and `STATUS.md` are mandatory. Everything else is born on need, never
pre-created. Filename case is **human ergonomics only** — uppercase sorts first in `ls` and
marks meta-files; no agent runtime loads any of these automatically (verified 2026-08-27,
@Epoch: auto-loading is exact-string match on reserved names, never a case heuristic). A
session file is read because a prompt points at it — so the prompts must point at it.

Case law (majkee, 2026-08-27): artifact names are uppercase in prose — RUNBOOK, STATUS, PAD,
POINT, RETURN, VERDICT. Disk case is exact and unchanging — `RUNBOOK.md`, `STATUS.md`,
`pad.*.md`, `_bus/`, `*.point.md`, `*.return.md`, `*.verdict.md`, `pulse.md`, `flag.md`,
`dock.md`.

## On gate closure

Promote what survives (evidence → the project's evidence home, results → commits or canon),
then **observations promote before retire** (gaveled majkee 2026-10-07): session-process files in
the bed — `raw/observations.*` · `*issues*` · `*support*` · `raw/note.*` · the receipt's carriage
facts — move verbatim to `<project>/.dev/observations/<slug>.<seat>.<date>.md` with an origin
header (source path · preservation commit · promoter). Retire REFUSES while any such file is
still in the bed: the head runs the check and a FAIL holds the retire. This completes
`res/csharp-head-protocol.md` §4 (that manifest classifies by work-value; this names the class it
lets fall through). Then **retire, and keep the bed** (Majkee 2026-12-07: *"This is stale
approach, collection of experiences yes"* — nablarva `.dev/session/eSharp/` decisions record §20;
all projects, his word to the guides seat 2026-12-08): write STATUS's closing snapshot
(`raw.guides/status/GUIDE.md` §The closing snapshot — `next: none — gate closed <date>`), remove
the session from `pulse.md`'s router line, and leave `session/<name>/` where it is, in Git. Do not delete it, `git rm --cached` it, or
add it to the project's `.gitignore`. Private files stay out of Git as before
([carriers §6](../bus/res/carriers.md)). This supersedes the untrack-and-ignore half of "retire, do
not delete" (gaveled majkee 2026-11-22); its no-delete half stands. Beds already untracked under
that rule are not ordered back by this guide; that stays with each owning head.
When the closure promoted ≥1 observation file, the closing head spawns **@agol once** (bounded:
read `<project>/.dev/observations/*`, return patterns across sessions + candidate improvements to
guides / skills / regimes; no verdict shape) → `.dev/observations/harvest.<date>.agol.md`; its
candidates enter the next RUNBOOK on any line as U-rows (gaveled majkee 2026-10-07, "all three"). PADs survive only when
they *are* the evidence artifact. A moved PAD leaves a one-line "moved, safe to delete" stub.

## Style laws

- Read once. If a section needs updating mid-session, it belongs in `STATUS.md`.
- Absolute paths in every prompt, always.
- One `gate:`. If you need two, you have two sessions.
- Point at canon, never reproduce it.
- Name the human as a participant when a PAD requires their hands — a RUNBOOK that hides its
  human dependency gets planned around, and the plan is wrong.

## Provisional coordination carry-forward

For authorized multi-seat work using the shared [file-poke bridge](../bus/res/file-poke.md),
the RUNBOOK's last chapter is `## Provisional coordination carry-forward`. It points to that
chapter and the owning development-line ledger; the [static template](ast/RUNBOOK.template.txt)
contains the small tail. Solo work that does not use the bridge omits it.

The complete lifetime, closure and retirement obligation lives in the BUS chapter's
[carry-forward section](../bus/res/file-poke.md#carry-forward-and-retirement), not in copies
inside RUNBOOKs. Carry the dependency through development until the accepted replacement's
head repairs/retires the shared chapter/manifest and updates authoring references and future
sessions for the covered scope. Preserve launched/frozen RUNBOOKs; active applicability changes
go in STATUS, and old references keep resolving through the retired chapter's tombstone.
This authoring clause does not rewrite the gate or frozen bytes of an already reviewed packet.
