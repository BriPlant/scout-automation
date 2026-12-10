# walkabout-live-casebuddy-v4-hotfix

## Metadata

- **Automation ID:** `znvbjhlhmwchu1ie`
- **Enabled:** `true`
- **Trigger type:** `schedule`
- **Schedule:** `cron: 0,30 9-16 * * 1-5`
- **Autonomy class:** **Autonomous**

## Purpose

Run `/walkabout` on a lighter weekday cadence with strict live auth rules, source-gated retrieval, and evidence-backed top CSS action selection.

## Output contract

- Source diagnostics including connection mode.
- Required data-point summary table.
- `cases_evaluated_count` and `actionworthy_count`.
- Up to 2 top action cases, each with evidence-backed next-action card.

## Guardrails

- Must execute `/live-connecting` once and follow strict fallback logic.
- Must fail with exact required failure messages when capability gates are not met.
- Surface only evidence-validated cases; missing evidence must be explicitly stated.
