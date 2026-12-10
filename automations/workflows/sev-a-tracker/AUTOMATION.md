# SEV A TRACKER

## Metadata

- **Automation ID:** `no2r8z50mwax7px1`
- **Enabled:** `false`
- **Trigger type:** `schedule`
- **Schedule:** `every hour`
- **Autonomy class:** **Autonomous**

## Purpose

Continuously assess Power BI/Fabric Sev A queue activity, classify authenticity/validity of Sev A declarations, and highlight customer/CSAM education patterns without taking outbound action.

## Output contract

- List of Sev A cases observed in period + currently active Sev A queue items.
- Per-case validity classification (`Likely valid`, `Possibly valid`, `Likely not valid`).
- Evidence bullets for each classification.
- Pattern section for repeats and education opportunities.

## Guardrails

- Reporting-only; no automated external messages/actions.
- Accuracy over volume.
- Explicit blocker reporting when access is unavailable.
