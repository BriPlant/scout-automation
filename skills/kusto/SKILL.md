# Kusto

## One-line summary
Investigate Power BI and Fabric support issues using backend telemetry.

## Full description
Use this skill for telemetry-driven investigation of Power BI/Fabric incidents. It can reason through request/activity IDs, WABI/PBIP/PQO/IcM cluster mapping, capacity behavior, query diagnostics, logs, and client telemetry to produce a concise support outcome.

## When to use
- A case has activity IDs, request IDs, timestamps, tenant/capacity IDs, or backend symptoms.
- UI symptoms need backend validation.
- You need concise diagnostic findings.

## Inputs
- Case ID and symptom.
- Timestamps, activity/request IDs, tenant/capacity/workspace/report identifiers.

## Outputs
- Telemetry findings.
- Probable cause or narrowed hypothesis.
- Recommended next troubleshooting steps.

## Example prompt
`/kusto investigate refresh failures for case 2609140050001602`

## Safety notes
Do not expose internal telemetry or confidential identifiers in customer-facing text.
