# SEV A TRACKER

## Metadata

- **Automation ID:** `no2r8z50mwax7px1`
- **Enabled:** `false`
- **Trigger type:** `schedule`
- **Schedule:** `every hour`
- **Autonomy class:** **Autonomous**

## Purpose

Continuously assess Power BI/Fabric Sev A queue activity, classify authenticity/validity of Sev A declarations, and highlight customer/CSAM education patterns without taking outbound action.

## Detailed workflow logic

1. **Scheduled scan**  
   Runs hourly (currently disabled) over relevant Power BI/Fabric queue scope.

2. **Case collection window**  
   Collects:
   - Sev A cases received in last hour
   - Sev A cases still active/waiting in queue view

3. **Per-case validation pass**  
   Reviews impact evidence and context signals:
   - business impact
   - production/user impact
   - deadlines/escalation pressure
   - outage/trend indicators
   - narrative consistency vs Sev A criteria

4. **Classification decision**  
   Assigns one status per case:
   - `Likely valid Sev A`
   - `Possibly valid Sev A - needs human review`
   - `Likely not valid Sev A`

5. **Evidence packaging**  
   Emits short evidence bullets explaining the classification choice.

6. **Pattern synthesis**  
   Aggregates repeats and behavior trends:
   - repeat customers
   - recurring non-valid Sev A patterns
   - CSAM/customer education opportunities
   - urgent human-review candidates

## Output contract

- List of Sev A cases observed in period + currently active Sev A queue items.
- Per-case validity classification (`Likely valid`, `Possibly valid`, `Likely not valid`).
- Evidence bullets for each classification.
- Pattern section for repeats and education opportunities.
- Explicit "no Sev A found" result when queue window is clean.

## Guardrails

- Reporting-only; no automated external messages/actions.
- Accuracy over volume.
- Explicit blocker reporting when access is unavailable.

## Failure behavior

- If queue systems are unreachable, report exact access/sign-in blocker and required remediation.
- If evidence is insufficient for certainty, prefer `Possibly valid - needs human review` over hard invalid conclusions.
