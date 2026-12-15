# Scheduled tasks — MBFloodMapping

One Windows Task Scheduler task watches the flood-layer cache for staleness. The data
refresh itself is deliberately manual (`Rscript R\refresh_flood_data.R`). Live settings
verified against Task Scheduler on 2026-09-20.

Fast path for a rebuilt PC: `D:\Dropbox\ClaudeCode\_scheduled-tasks\restore-all.ps1`.
Master index: `D:\Dropbox\ClaudeCode\SCHEDULED-TASKS.md`.

## Prerequisites on a new PC

- Folder `D:\Dropbox\ClaudeCode\MBOpenData\MBFloodMapping` with `data\layers.yml` and `web\data\layers.json`.
- Windows PowerShell 5.1. No R, git, node or network access is needed by the check itself.
- `..\mb-parcelsearch\alert-lib.ps1` and `..\mb-parcelsearch\alert-email.local.txt` (the check dot-sources the shared alert library by absolute path; override with `-ParcelSearchRoot` or `MB_PARCELSEARCH_ROOT`).
- ntfy topic `mbps-flood-refresh-jks`.

## The task

| Task | Schedule | Runs |
|---|---|---|
| mbfloodmapping-staleness | daily 09:20 | `flood-staleness-check.ps1` |

`powershell.exe -NoProfile -ExecutionPolicy Bypass -File "<folder>\flood-staleness-check.ps1"`,
LogonType S4U, RunLevel Limited, 15 min limit, StartWhenAvailable, allowed on battery.

## Recreate

Run from an **elevated** prompt (S4U needs admin; unelevated it registers Interactive and
only warns). Idempotent.

```powershell
cd D:\Dropbox\ClaudeCode\MBOpenData\MBFloodMapping
powershell -ExecutionPolicy Bypass -File schedule_flood_check.ps1
Get-ScheduledTask mbfloodmapping-staleness | Select TaskName, @{n='Logon';e={$_.Principal.LogonType}}
```

## What it does

Alerts (email plus ntfy) when the oldest `refreshed_iso` in `data\layers.yml` is more than
365 days old, or when `web\data\layers.json` (what Vercel serves) no longer matches
`data\layers.yml`. One reminder per month per condition, tracked by
`logs\flood-alert-stamp.txt` and `logs\flood-drift-stamp.txt`. `mb-parcelsearch-task-health`
discovers this task by scanning `schedule_flood_check.ps1` and runs 20 minutes later.

## Known drift

None. The registrar does not record the prior logon type, so it cannot tell "never S4U"
from "just downgraded"; check the logon type after running it.
