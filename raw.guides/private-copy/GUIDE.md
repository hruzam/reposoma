---
title: private-copy — private, Git-ignored files between hosts, never through Git (pointer)
scope: private-copy
audience: operator + agent + builder
machine: both
verified: 2026-12-02
half_life_days: 14
verify_cmd: python3 ~/ia-sync/_staging/private-copy/private_copy.py --registry ~/ia-sync/_staging/private-copy/registry.reposoma.json --list
---

# private-copy — pointer

## When to reach for this, and what to type

You move private, Git-ignored files from home to another host (office, monitor). Two tools:

- **Edited folders** (the vaults `.majkee/` and `.hlm/`, decisionRag's notes): `rsync` from home, dry run first,
  home wins with old copies kept aside. Page: `/germline private-rsync`
  (source `~/ia-sync/germline/programs/private-rsync/controller.md`). Majkee, block 53: "yes rsync".
- **Write-once cargo that agents copy by an approved allowlist:** the private-copy engine. It never replaces a file, so
  it cannot carry edits.

```sh
python3 ~/ia-sync/_staging/private-copy/private_copy.py --registry <registry>.json --list
```

- **Majkee:** your helper is `.majkee/helpers/private-copy/HELP.md`: the lesson, the rsync steps, what not to do.
- **Agents:** real rsync runs to other hosts are Majkee's or the germline engineer's (block 51). The draft
  `majkee-vault` row in the engine's registry is retired by block 53; never approve it.
- **Builders:** the README next to the engine. On any disagreement the code wins.

## Where things are

- Engine, README, tests, draft reposoma registry: `~/ia-sync/_staging/private-copy/`
  (deploy-inert; committed `d31dfc6`; a Codex audit is running before any promotion).
- nablarva's own copy: branch `private-sync` in nablarva, not merged.
- Design record: nablarva `.dev/session/relay-X3-tests/_bus/` POINT/RETURN 63 and 76.

## Status

The rsync page is tested (POINT 101: a real run on a scratch pair, dry runs only against office and monitor). The
engine is staging; its final home waits on the germline lead. When either moves, update this pointer and the HELP.
