---
kind: issue-card
date: 2026-12-05
brand: claude
found_by: claude (office session, 2026-12-06)
project: ia-sync
root: ~/ia-sync
where: tailscale node keys of office (hruzam-120922) · home (hruzam) · monitor (hruzam-mntr) — tailnet admin console + `tailscale status --json`
defect: tailscale node keys expire on their own every 180 days, silently cutting the expired host off the tailnet (tso/ssh/piql fail both ways) while the admin console still shows it "online"
assoc: [tailscale, tailnet, node-key-expiry, tso, ssh, office, home, monitor, connectivity, recurring, 180-days]
severity: high
pointers:
  - ~/ia-sync/journal.host-cleanup.md   # entry "OFFICE — 2026-12-06 · tailnet outage: node-key expiry"
  - ~/ia-sync/machines.json             # node IDs, to confirm identity after a re-login
origin: issue
recorded: 2026-12-06
---

This recurs on a fixed cycle, so it went straight into `routines/` (issue-card path 1). The
filename date is when it was first seen: office's key expired at 2026-12-05 01:19.

## Next due (update after each renewal)

| host    | key expiry  |
|---------|-------------|
| monitor | **2027-05-11** ← first |
| office  | 2027-06-04 |
| home    | 2027-06-04 |

Check in late April 2027, or retire this card once expiry is disabled on all three
(see Permanent fix).

## Symptom (as observed 2026-12-05/06)

- `tso` from office reached no peer; home could not reach office.
- The admin console showed every machine "online", because tailscaled still talks to control.
  An expired machine carries an **Expired** badge, which is easy to miss.
- On the expired host: `tailscale status` prints `Logged out.` and `BackendState` is
  `NeedsLogin`. The tailnet IP is gone from `tailscale0`.
- From a healthy peer: `tailscale ping <host>` prints `peer's node key has expired`.
- In the log: `journalctl -u tailscaled | grep NeedsLogin` shows
  `Running -> NeedsLogin` with no logout command before it.

Office and home were enrolled close together and expired together. Fixing one host exposed
the other, so expect a pair.

## Automatic reminder (shell start, office + home)

Since 2026-12-06, `_ts_key_check` in `~/ia-sync/zsh/system/tailscale.zsh` runs from
`_ts_header` on every interactive shell. It prints nothing when all keys are fine. It
prints `⚠ tailnet: <host> key expires in Nd` once any machines.json node is within
`TS_KEY_WARN_DAYS` (default 30), and `✖ THIS HOST IS LOGGED OUT` if this host is in
NeedsLogin. Monitor runs no startup probe, but office and home see its key as a peer.
Test it with `TS_KEY_WARN_DAYS=400 zsh -i`.

## Check (any host, by hand)

```bash
tailscale status --json | jq -r '.Self.HostName+" "+(.Self.KeyExpiry//"none"), (.Peer[]|select(.HostName|test("hruzam"))|.HostName+" "+(.KeyExpiry//"none"))'
```

`none` means expiry is disabled for that node, which is the goal.

## Fix (per expired host, operator, needs a browser)

1. On that host, run `sudo tailscale login`, open the printed URL and approve. If the
   saved flags clash, use `sudo tailscale up <usual flags>` instead. Never use `--reset`
   unless you mean to wipe the saved settings.
2. Verify with `tailscale status` (peers listed) and `tailscale ping <peer>` (pong).
3. Confirm `.Self.ID` still matches `machines.json`. A re-login keeps the node ID.
4. If the expired host is remote, you cannot reach it over the tailnet. Re-login has to
   happen at the machine or through some non-tailnet path.
5. Update the "Next due" table above.

## Permanent fix (still open, operator)

In the admin console, open each machine → `⋯` → **Disable key expiry**. Do this for office,
home and monitor. Once the check prints `none` for all three, this card can fold to
`archive/` (majkee's call).
