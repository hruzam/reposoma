---
title: Project base pattern — five files, five questions (quick matrix)
scope: project-base-pattern
audience: operator + agent
machine: both
verified: 2026-12-05
---

# Project base pattern — flag · pulse · PROJECT.yaml · RUNBOOK · STATUS (quick matrix)

`tier: raw.guides · quick reference, NOT canon — on any disagreement the sources win`
`sources: raw.guides/runbook/GUIDE.md (RUNBOOK; pulse seam, gavel 2026-08-27) · raw.guides/status/GUIDE.md`
`  · the project's AGENTS.md "Read order" and its flag (locks)`
`history: 2026-06-30 (office): flag · pulse · PROJECT.yaml. Rewritten 2026-12-05: router pulse, session pair.`
`lineage: raw.guides/bootstrap-new-project.md §5 — historical only, not authority for the read order or the pulse seam`

> Five files answer five different questions. A project keeps three; each session keeps two. Lose a
> distinction and you get re-litigation (no flag), a lost seat (no router), ungoverned tools (no
> contract), a session without a gate (no RUNBOOK), or two next actions (STATUS duplicated).

## The essence (one breath each)

- **flag.md = memory** — what is decided and locked. Settled, past tense.
- **pulse.md = router** — which sessions are active: slug, gate, STATUS path. No narrative, no next action.
- **PROJECT.yaml = contract** — what the project is, for tools. Machine-readable.
- **RUNBOOK.md = the session's fixed part** — gate, seats, one prompt per seat, shared rules. Read once.
- **STATUS.md = the session's live position** — the only doing-state for its gate.

**The session's wake-up authority is its RUNBOOK prompt + shared rules + STATUS;** no separate handoff
folder is required. Follow the project's entry read order (below). Read pointed notes and evidence only
when needed; a reference required for safe recovery or the next action stays a prerequisite and counts
in the reading budget.

## Read order (the default, where a project adopts it)

AGENTS.md → your pulse entry → your RUNBOOK prompt + shared rules + STATUS → the flag index (a lock's
body only when your task touches it) → the rest on demand. Nablarva adopted this sequence in 2026-12.
Each project's AGENTS.md "Read order" is the authority for that project.

## Matrix

| axis | **flag.md** | **pulse.md** | **PROJECT.yaml** | **RUNBOOK.md** | **STATUS.md** |
|---|---|---|---|---|---|
| **answers** | what is locked | which sessions are active | what the project is | gate, seats, prompts | where this session stands |
| **scope** | project | project | project | one session | one session |
| **tense** | past, settled | present, routing | standing | fixed for the session | present, live |
| **changes** | append; supersede, never edit | when a session opens or closes | deliberately, gated | never mid-session | by its `status_owner` |
| **read** | its index, if any; a lock when touched | your entry only | on demand | your prompt + shared rules | at wake and resume |
| **if missing** | settled things re-litigated | a seat cannot find its session | tools ungoverned | no gate, no delimitation | no next action, or two |

## The temple caveat (the part that catches people)

**reposoma is the exception by nature** — it is the meta-repo, not a project, so it has **no project
pulse and no sessions**. `temple/decisions/index.md`: *"the substrate has no volatile session/pulse — that
is per-project. Locks live here."* Sessions are authored in the owning project
(`raw.guides/runbook/GUIDE.md` §Authored where it lives).

| role | a normal project | reposoma (the temple) |
|---|---|---|
| **flag** (locks) | `flag.md` | `temple/decisions/index.md` (0001…) |
| **pulse** (router) | `pulse.md` | none (per project only) |
| **contract** | `PROJECT.yaml` | none; `registry/` (cross-project map) + each project's own `PROJECT.yaml` |
| **RUNBOOK + STATUS** | one pair per session folder | none (doctrine and the inert template only) |

## Confidence

This card is a convenience snapshot. PROJECT.yaml's full field schema lives in `tools/agentctl.spec.md` per
project; the session files' laws live in the runbook and status guides. If this card disagrees with them,
they win.
