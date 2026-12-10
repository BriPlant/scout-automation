# walkabout-live-casebuddy-v4-hotfix

## Metadata

- **Automation ID:** `znvbjhlhmwchu1ie`
- **Enabled:** `true`
- **Trigger type:** `schedule`
- **Schedule:** `cron: 0,30 9-16 * * 1-5`
- **Autonomy class:** **Autonomous**

## Purpose

Run `/walkabout` on a lighter weekday cadence with strict live auth rules, source-gated retrieval, and evidence-backed top CSS action selection.

## Detailed workflow logic

1. **Auth bootstrap gate (mandatory)**  
   Executes `/live-connecting` exactly once and attempts strict live context reuse/bootstrap.

2. **Compatibility fallback gate**  
   Uses `/connecting` only when `/live-connecting` explicitly permits compatibility fallback.

3. **Hard-stop failure gates**  
   Must terminate with exact required failure messages when:
   - live bootstrap cannot be established
   - authorized retrieval gate fails (401/403/authz)

4. **Source selection order**  
   Uses CaseBuddy primary source first: `Case Triage (any)` + `brplant TA` + `All Engineers`.  
   If primary fails, falls back to fixed engineer roster scope.

5. **Per-case evidence minimum**  
   For each candidate case, requires:
   - incident header/state metadata
   - latest activity timeline
   - latest inbound/outbound email content
   - latest notes/annotations
   - PG/IcM/bug + ETA/fix-train indicators when present

6. **Action ranking and pruning**  
   Ranks deep-checked cases and emits maximum 2 immediate CSS action cases.

7. **Output packaging**  
   Produces required diagnostics + summary table + count metrics + per-case action cards.

## Output contract

- Source diagnostics including connection mode.
- Required data-point summary table.
- `cases_evaluated_count` and `actionworthy_count`.
- Up to 2 top action cases, each with evidence-backed next-action card.
- Explicit evidence-gap fields for surfaced cases when data is missing.

## Guardrails

- Must execute `/live-connecting` once and follow strict fallback logic.
- Must fail with exact required failure messages when capability gates are not met.
- Surface only evidence-validated cases; missing evidence must be explicitly stated.

## Failure and degraded-mode behavior

- Primary-source failure alone does not fail run if roster fallback succeeds.
- If both primary and fallback fail, run returns source-capability failure.
- If evidence is incomplete for a surfaced case, output must include exact missing source and cannot claim full confidence.
