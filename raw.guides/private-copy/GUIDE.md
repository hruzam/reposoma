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

You move private, Git-ignored files from one host to another (home, office, monitor) by an approved
allowlist. Today the only cargo is reposoma's `.majkee/`, which home drives to the other hosts (L22′).

```sh
python3 ~/ia-sync/_staging/private-copy/private_copy.py --registry <registry>.json --list
```

- **Majkee:** your helper is `.majkee/helpers/private-copy/HELP.md` (commands, outputs, codes, what is not ready).
- **Agents:** the `.majkee` row is `operator_only`. Majkee runs it himself; an agent never does.
- **Builders:** the README next to the engine. On any disagreement the code wins.

## Where things are

- Engine, README, tests, draft reposoma registry: `~/ia-sync/_staging/private-copy/`
  (deploy-inert, uncommitted, home only, on 2026-12-02).
- nablarva's own copy: branch `private-sync` in nablarva, not merged.
- Design record: nablarva `.dev/session/relay-X3-tests/_bus/` POINT/RETURN 63 and 76.

## Status

Staging. Not runnable to another host yet; the HELP's "Not ready yet" lists why. The engine's final
home waits on the germline lead. When it moves, update this pointer and the HELP's paths.
