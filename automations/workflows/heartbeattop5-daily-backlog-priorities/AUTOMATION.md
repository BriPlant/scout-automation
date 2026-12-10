# HeartBeatTop5 daily backlog priorities

## Metadata

- **Automation ID:** `722pdalvmwax7mj5`
- **Enabled:** `true`
- **Trigger type:** `schedule`
- **Schedule:** `every weekday at 10:30am`
- **Autonomy class:** **Semi-autonomous** (asks for case list, then runs end-to-end)

## Purpose

Run the `/heartbeattop5` backlog-priority flow and produce a stable `BrisAutoBacklog.html` dashboard with actionable, editable output for customer emails, internal Teams pings, and bulk-copy workflows.

## Why this is semi-autonomous

- It triggers automatically on schedule.
- It pauses for Brittany's case-list input.
- After input, it proceeds autonomously with analysis and dashboard generation.

## Output contract

- Stable `BrisAutoBacklog.html` artifact.
- Top 5, low-fruit, troubleshooting deep-dive, internal follow-up, and ready-reply views.
- Per-action readiness states and bulk-copy controls.
- Explicit blockers where data/owners/tracking fields are missing.

## Guardrails

- No outbound sends without explicit confirmation.
- Deep-thread accuracy required before surfacing user-actionable content.
- Troubleshooting/identifying cases must run deep-dive analysis before recommendations.
- DTM/Nebula/JIT paths must be actively attempted; missing access must be explicitly logged.
