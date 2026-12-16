# Teardown runbook — devicelab capture labs (Sat 19 Dec)

**Status: DRAFT. Do not execute.** Destroying these labs is irreversible and waits for the
coordinator's explicit go on Saturday. This runbook documents the steps only.

## Scope

Two leased devicelab capture labs, both in Forward org 130:

| Lab | Deployment ID | Forward network | Lease end |
|-----|---------------|-----------------|-----------|
| dl-batch1 (certified containers: eos, iol, ioll2, xr, linux) | `fd5c4038-d666-44f5-ac4b-65c4e9f43a38` | 7108 | 2026-12-18T21:03:39Z (extended Thu 17 toward Sat 19) |
| dl-batch2j (Juniper VM: vjr + linux) | `dba81046-18c3-48a9-8a1c-e68bb42441e6` | 7115 | 2026-12-18T21:10:30Z (extended Thu 17 toward Sat 19) |

**NEVER touch `49ed0a31-8a37-475d-a5d3-5bf59a6e1c14`** (the board-demo lab, Forward 7096,
lease disabled). It is out of scope for every step here.

All `forgectl` commands run on **jaco**:
`ssh -o BatchMode=yes jaco '~/.local/bin/forgectl <args>'`.

## Preconditions (gate — all must hold)

1. **Coordinator has given the explicit go** for Saturday teardown (in their own words).
2. **devicelab has exported everything first** (Step 0) and confirmed in writing it no longer
   needs either lab.
3. You have re-read each lab's lease/health immediately before (Step 1), so the record is current.

## Step 0 — devicelab exports first (do NOT destroy until confirmed)

Destroy deletes the lab and its runtime state irreversibly. Before teardown, devicelab must
confirm all capture evidence is committed/pushed and nothing is mid-run:

- [ ] All **CLI capture evidence** committed/pushed (e.g. the XR CLI set, PR #15, and any
      later batches) — merged or at least pushed to a durable branch.
- [ ] All **NETCONF capture evidence** exported (XR commit/confirmed-commit/rollback;
      vjunos/vjr captures once its login lands) — `<hello>`/capability dumps and per-scenario
      outputs saved out of the lab.
- [ ] Any **device logs / show-tech** devicelab wanted are pulled off the nodes.
- [ ] Host-key records and the `allowed-deployments` entries are no longer needed live
      (they can stay on jaco; just note the labs will stop answering).
- [ ] devicelab has **no capture session in flight** against either lab (one-at-a-time runner idle).
- [ ] devicelab posts explicit "done with dl-batch1 and dl-batch2j — safe to tear down".

> Note: the Forward **snapshots** for 7108/7115 live in Forward, not in the KNE lab; if any
> snapshot/evidence must be retained from Forward, export it before teardown as well.

## Step 1 — record pre-teardown state (read-only, for the record)

```sh
for id in fd5c4038-d666-44f5-ac4b-65c4e9f43a38 dba81046-18c3-48a9-8a1c-e68bb42441e6; do
  echo "== $id =="
  ssh -o BatchMode=yes jaco "~/.local/bin/forgectl deployments health  $id"
  ssh -o BatchMode=yes jaco "~/.local/bin/forgectl deployments lease   $id"
  ssh -o BatchMode=yes jaco "~/.local/bin/forgectl deployments get      $id" | \
    jq '{forwardNetworkId, name: .deployment.name}'
  ssh -o BatchMode=yes jaco "~/.local/bin/forgectl deployments topology $id" | \
    jq -r '.nodes[]? | "\(.id) \(.kind)"'
done
```

Capture the output (lease end, forwardNetworkId, node list) into the report before destroying.

## Step 2 — destroy (ONLY after Step 0 + coordinator go)

Use the named `destroy` command (it requires `--yes`; do **not** use `deployments action … destroy`,
which skips the guard). Destroy prints a `warning:` line first if the lab is shared/collected by
others — read it; if it warns, pause and confirm with the coordinator before proceeding.

```sh
# dl-batch1
ssh -o BatchMode=yes jaco "~/.local/bin/forgectl deployments destroy fd5c4038-d666-44f5-ac4b-65c4e9f43a38 --yes"

# dl-batch2j
ssh -o BatchMode=yes jaco "~/.local/bin/forgectl deployments destroy dba81046-18c3-48a9-8a1c-e68bb42441e6 --yes"
```

Tear down **dl-batch2j first** if you want to free the heavy vjunos VM capacity soonest; order
otherwise does not matter. If you only need to free capacity but keep a lab recoverable, use
`deployments stop <id>` instead of destroy (reversible with `deployments start`).

## Step 3 — post-teardown checks

```sh
# 1. Both deployments gone from the caller's list
ssh -o BatchMode=yes jaco "~/.local/bin/forgectl deployments list" | \
  jq -r '.deployments[]?.id'          # expect: neither fd5c4038… nor dba81046… present

# 2. Each is gone / not-ready (health should error or report destroyed)
ssh -o BatchMode=yes jaco "~/.local/bin/forgectl deployments health fd5c4038-d666-44f5-ac4b-65c4e9f43a38"
ssh -o BatchMode=yes jaco "~/.local/bin/forgectl deployments health dba81046-18c3-48a9-8a1c-e68bb42441e6"

# 3. Forward networks 7108 / 7115: confirm their state (they were auto-created in org 130;
#    verify whether they are retained or cleaned, and note it — do not delete anything by hand).
#    Read-only, from bazzite via the tunnel helper:
/var/home/gary/.local/share/skyforge-inspector/fwdget.sh "/api/networks/7108/snapshots?includePredicted=true" | jq 'length? // .'
/var/home/gary/.local/share/skyforge-inspector/fwdget.sh "/api/networks/7115/snapshots?includePredicted=true" | jq 'length? // .'
```

Then confirm:

- [ ] Quota freed: a new lab could be launched (persistent slot still only 49ed0a31; the two
      leased slots are now free).
- [ ] No orphaned **sandbox** attachments referencing these deployments:
      `ssh -o BatchMode=yes jaco "~/.local/bin/forgectl sandbox status"` — attachments should
      not list fd5c4038/dba81046 (none were created by us; confirm anyway).
- [ ] **49ed0a31 still healthy and untouched:**
      `ssh -o BatchMode=yes jaco "~/.local/bin/forgectl deployments health 49ed0a31-8a37-475d-a5d3-5bf59a6e1c14"`
      → `ready: true`, and `deployments lease 49ed0a31…` → `status: disabled`.
- [ ] Append a timestamped teardown entry to `~/supervisor/briefs/skyforge-report.md` with the
      Step-1 record, the destroy output, and these checks.

## Abort / rollback

A destroy **cannot be undone** — there is no rollback. If anything is uncertain at Step 2, stop:
use `deployments stop <id>` (reversible) to free capacity while keeping the lab, and escalate to
the coordinator. Only proceed to `destroy --yes` once Step 0 and the coordinator go are both in hand.

## Guardrails

- Only run Step 2 on the coordinator's explicit Saturday go.
- Never run any destroy against `49ed0a31` (demo lab).
- `destroy` always requires `--yes`; never substitute `deployments action … destroy` (no guard).
- If `destroy` emits a `warning:` (shared/collected), pause and confirm before continuing.
