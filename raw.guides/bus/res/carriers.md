---
title: Carriers — look, send one pointer line, watch the return file, record, commit
chapter-of: bus
audience: operator + agent + controller
machine: both
verified: 2026-12-08
status: DRAFT — Majkee 2026-12-04 ("carriers chapter yes"); audited by the other vendor; committed 2026-12-04
nav:
  - {at: "# Carriers — how a pointer reaches a seat, and what the head records and commits", read: wake}
  - {at: "## 1 · Look before you type", read: "before: typing into a pane"}
  - {at: "## 2 · Send one pointer line", read: "before: sending a pointer"}
  - {at: "## 3 · Watch the return file, not the pane", read: "before: waiting on a return"}
  - {at: "## 4 · Record", read: "before: writing the bus, the poke log, a decision block or STATUS"}
  - {at: "## 5 · Commit through the committer", read: "before: commit or push"}
  - {at: "## 6 · Privacy on public repos", read: "before: writing to a public repo or a public file"}
  - {at: "## 7 · The card holds its team (Majkee agreed, 2026-12-04)", read: "before: pairing two seats"}
---

# Carriers — how a pointer reaches a seat, and what the head records and commits

`what: the practice under file-poke's agreement, from a Nablarva relay line's notes (2026-11-29 to 12-04, 100+ POINTs).`
`beside: ../GUIDE.md (POINT, RETURN, VERDICT) · file-poke.md (agreement, rhythm, fallback, tools). Project rules first.`
`retires: §1–3 with file-poke; §4–7 then move to their own homes (file-poke, "Carry-forward and retirement").`

A **carrier** here is the way a pointer line reaches a seat: typed into its pane, or queued. It is not the
tunnel's carrier role (`raw.guides/tunnel/res/multi-seat.md`).

**Any seat may talk to any seat, unless something specifically forbids it** (Majkee, 2026-12-04). The seat's
binding, its task scope and its runtime permissions still hold.

The order: **look → send one pointer line → watch the return file → record → commit through the committer.**

## 1 · Look before you type

Look right before you type, every time: `bash ~/.germline/programs/pane-look/scripts/look.sh %N`. A look from
minutes ago does not count.

- Type only when **every** row of pane-look's `checklist.md` passes: the intended seat, no tmux mode, the input row
  found by position, no dialog, the row empty, the seat idle, the screen settled. The script reports; it does not
  check all of these. Program: `~/.germline/programs/pane-look/controller.md`.
- On a private tmux server, give the same `-S <socket>` to `look.sh` and to every `tmux` call below.
- Someone may be typing (the operator often is): then type nothing. Hand him the line, or wait and look again.

## 2 · Send one pointer line

The task lives in a file; the line only points to it. One task file per seat, shaped as the GUIDE's POINT. It names
a RETURN path that does not exist yet, a deadline, and the RETURN's last line: `frozen — <seat>`. A read-only
question is a POINT with read-only gates.

**The line (tested shape):**

```text
[POINT NN] from <sender> of <session> (<operator>, <where his word is recorded>: <why>) -> read <absolute POINT path> ; ack: write <absolute RETURN path> ; no poke
```

**To a Claude seat, in two phases.** Phase 1: paste once, then read back by position.

```sh
tmux send-keys -t %N -l "$line"
sleep 1; bash ~/.germline/programs/pane-look/scripts/look.sh %N
```

Read the input row at the caret and its wrapped rows. Joined, they must be exactly `$line`: nothing before it,
nothing after it, nothing missing. A grep of the whole screen is not a read-back; it can match history.

Phase 2, only if the read-back is exact: one Enter, then look again.

```sh
tmux send-keys -t %N Enter
sleep 1; bash ~/.germline/programs/pane-look/scripts/look.sh %N
```

Never a second paste or a second Enter. A mismatch or an unclear result: no Enter. Report it to the operator; do not
retry (checklist row 8).

**To a Codex seat: queue it,** `codex queue --thread <id|name> --message "$line"`.
- It does not type into the operator's draft. It may still start a turn while he types.
- On a busy seat the line starts a new turn after the current one ends.
- Thread ids live in the session's roster, not here.

A sent line does not prove the seat read it (file-poke, step 5).

## 3 · Watch the return file, not the pane

Run this in the background. It ends at the freeze line or at the deadline, whichever comes first.

```sh
end=$(( $(date +%s) + 3600 ))     # the POINT's deadline, in seconds from now
until tail -n 1 "$RETURN" 2>/dev/null | grep -q 'frozen — ' || [ "$(date +%s)" -ge "$end" ]; do sleep 15; done
tail -n 1 "$RETURN" 2>/dev/null | grep -q 'frozen — ' && echo "frozen $(date -u +%FT%TZ)" || echo "deadline passed"
```

- The RETURN path is new for each POINT, so an old file cannot answer it. A pause alone does not prove the writer
  finished; the freeze line does.
- Deadline passed: a check-in by file-poke's "Keep rhythm", not a second send.
- Pane acks get lost when the operator types; files do not. So the line ends `no poke`, and the sender watches the
  file. Arrival is not acceptance: the VERDICT closes the cycle.

## 4 · Record

**The bus.** Its disk contract and single-writer rule are in the GUIDE. A writer freezes its own RETURN with the
freeze line. Private data in another seat's frozen file: ask its writer to remove it. If the writer does not, the
head may redact it (Majkee, 2026-12-04), privacy only: first keep the original as a private copy (a private folder,
never Git), then add a dated "head's note" saying what kind of thing was removed and why, never the content.

**The poke log.** One `## pNN` entry per line typed into a Claude pane, whoever types it, Claude or Codex; the typing
seat writes it (Majkee, 2026-12-04). The entry: what the look showed, the line, the carrier and the time, and
`operator had to step in: yes|no`.
- A queued send gets no entry: its POINT and RETURN are the record. Exception: log it if the operator had to step in.
- The last field counts the operator's interventions. A carrier that often needs him is not working.
- Home: the session's `raw/pokes.log.md`.

**The decision file.** One numbered block per message from the operator: the UTC time, his words **verbatim**, then
"How the head reads it". Never edit his words. Home: one file in the session's `raw/`.

**STATUS.** Its fields are in `raw.guides/status/GUIDE.md`. Write its YAML block with a script, then parse it back
with `yaml.safe_load`. Inside single quotes, double each apostrophe (`'Majkee''s'`).

**Times.** Take every time from `date -u`, in the same command that writes it. Estimated times were a repeat fault.

## 5 · Commit through the committer

- **The head does not commit.** It writes a POINT to the seat that commits: the session's controller, or the seat
  the operator names. The POINT names the exact paths, what never to stage (other sessions' files, the operator's
  files, private folders), the commit message, and a plain push.
- **Who commits and pushes is operator policy, per project.** Majkee's (2026-12-02): a Codex seat pushes, because
  Claude seats here stop on a `git push` permission dialog. That is his setup, not a rule of either CLI. No rebase,
  force or amend, unless the operator rules a named exception in writing.

**The committer's checklist.** One command at a time. Go on only when its gate holds; any other result: stop and
report. From step 2 until the push is checked, no seat edits the named paths and no seat stages in this tree.

1. `git fetch origin <branch>`, then `git merge --ff-only origin/<branch>`. Gate: both succeed. Not `git pull`:
   where `pull.rebase=true` (ia-sync's own config) a pull rebases, and a rebase refuses any dirty tree. A
   fast-forward merge goes through a dirty tree unless it would touch a dirty path; then stop and report (Majkee,
   2026-12-08).
2. `git diff --cached --quiet`. Gate: exit 0, nothing staged yet. Someone else's staged work: stop, and leave it.
3. `git add -- <paths>`, then `git diff --cached --name-only`. Gate: exactly the named files.
4. `TREE=$(git write-tree)`: the index the scan reads.
5. `scan_staged <private folder>...` (below). Gate: no STOP, and a person has judged every count above zero and
   every binary file.
6. `git commit -m "<message>"`, with no pathspec: it commits the scanned index. Gate: it succeeds.
7. `git rev-parse 'HEAD^{tree}'`. Gate: it equals `$TREE`.
8. `git fetch origin <branch>`, then `git log --oneline origin/<branch>..HEAD`. Gate: both succeed, and every listed
   commit is one the POINT asked for. Another session's commit: hold, and ask its head or the operator.
9. `git push origin <branch>`. Gate: it succeeds. Refused: stop and report; no rebase.
10. `git fetch origin <branch>`, then `git merge-base --is-ancestor <commit> origin/<branch>`. Gate: exit 0. The
    commit id and the push result go in the committer's RETURN; the head checks them the same way.

Do not use `git commit -- <paths>`: it commits the files as they are on disk, which can differ from the scan.

### The scan

A heuristic for a person to review: a zero is not a clean certificate. It reads the added lines inside the staged
hunks and the staged paths, and prints counts and STOPs, never a hit or a path. It counts binary files but cannot
read them: review those by hand. Paste it once per shell (bash or zsh, GNU `find`).

```sh
scan_staged() {  # args: each private folder (a vault, a private repo)
  local re='[A-Za-z]{2,}[_-][A-Za-z0-9_-]{20,}|(AKIA|ASIA)[0-9A-Z]{16}|eyJ[A-Za-z0-9_-]{8,}\.[A-Za-z0-9_-]{8,}|[0-9a-fA-F]{32,}|[A-Za-z0-9._%+-]+@[A-Za-z0-9-]+\.[A-Za-z]{2,}|PRIVATE KEY|ssh-(ed25519|rsa) AAAA|([0-9]{1,3}\.){3}[0-9]{1,3}|[0-9A-Fa-f]{1,4}(:[0-9A-Fa-f]{0,4}){3,}'
  local paths diff add names p i=0
  paths=$(git -c core.quotePath=false diff --cached --name-only --no-color 2>/dev/null) && [ -n "$paths" ] || { echo "STOP: nothing staged, or not a repo"; return 1; }
  diff=$(git diff --cached -U0 --no-color --no-ext-diff --no-textconv 2>/dev/null) || { echo "STOP: the staged diff cannot be read"; return 1; }
  add=$(printf '%s\n' "$diff" | awk '/^diff --git /{h=0; next} /^@@ /{h=1; next} h && /^\+/{print substr($0, 2)}')
  echo "shapes: added lines $(printf '%s\n' "$add" | grep -c -E "$re"), paths $(printf '%s\n' "$paths" | grep -c -E "$re"); binary files $(printf '%s\n' "$diff" | grep -c '^Binary files ')"
  for p in "$@"; do i=$((i+1))
    names=$(set -o pipefail; find "$p" -type f -not -path '*/.git/*' -printf '%f\n' 2>/dev/null | sort -u) && [ -n "$names" ] \
      || { echo "STOP: private folder $i is missing, unreadable or empty"; return 1; }
    echo "folder $i names: added lines $(printf '%s\n' "$add" | grep -c -F -f <(printf '%s\n' "$names")), paths $(printf '%s\n' "$paths" | grep -c -F -f <(printf '%s\n' "$names"))"
  done
}
```

- Shapes: prefixed tokens (`ghp_…`, `sk-proj-…`), cloud access keys, JWTs, long hex, mail addresses, private and SSH
  keys, IPv4 and IPv6 addresses. Commit ids and SHA-256 values are expected hits.
- A count above zero: look at the hits in your own terminal, never in a shared file, and judge each one. A short
  common name (`README.md`) is noise, not a ban; a pointer to a helper path may be public. (It caught a head three
  times in one day, 2026-12-02.)

## 6 · Privacy on public repos

**"Private" means: must not be published on a public remote** (Majkee, 2026-12-04). It does not mean hidden from
agents; agents may read private data for assigned work. In the strict sense, private is what could leak harm:
safety leaks (project, system, CLI) such as credentials, secret tokens and keys; personal data, such as bank access;
customer data under contract.

- **A vault is private as a whole.** That is simpler than sorting its files. It stays out of Git and travels between
  hosts by `private-rsync` (`~/.germline/programs/private-rsync/controller.md`). Each project names its vaults.
- **May be public:** helper-path pointers, thread and session ids. **Is the remote public?**
  `gh repo view <owner>/<repo> --json visibility -q .visibility`.
- **In public files and returns:** counts, sizes, and paths of public files. Never the contents of a private file,
  never a file name from inside a vault. Evidence that holds secrets (a test run's folder): counts and names only.
- **Already pushed?** Taking it out of history is a rewrite: a written plan, an audit, and the operator's word for the
  force push. A secret that was public must be rotated anyway: a rewrite cannot recall a copy.

## 7 · The card holds its team (Majkee agreed, 2026-12-04)

**Reconciled 2026-12-07 with roster.** Choose the task-shaped composition in [roster](../../runbook/res/roster.md). The work it governs still names an
executor, an independent other-vendor review where applicable, and a committer when it needs Git effects; these are
functions, not a requirement for four separately awake CLIs. Shared seats join by POINT. One-shot work goes to
subagents.

**A task card names its pair:** an executor and an auditor. The head navigates; it does not carry each round.

- **The pair loops directly.** The auditor sends findings straight to the executor, not through the head; the
  executor fixes; the auditor rechecks. The card names the round limit (three worked). Then the auditor returns to
  the head **once**: PASS, or STOP with what is still open.
- **Sequence inside a pair. Parallel between pairs** whose files do not overlap.

**Before you pair two seats, check that each can reach the other.** Each side needs a carrier its own seat allows:
tmux for a Claude pane, `codex queue` for a Codex thread. A seat's hooks or permissions can refuse one. If one side
cannot reach the other, the loop becomes a relay through the head, and every round costs the head a turn. Then pick
another pair, or name the head as the relay in the card. (Seen 2026-12-04: an auditor's shell hook refused
`codex queue`.)
