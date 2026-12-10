---
name: "case-patterns-to-product-fixes"
description: "Cluster support cases into product improvement opportunities backed by customer impact and support-cost evidence. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
---

## DFM auth guardrails (global, mandatory)
- Centralized bootstrap: invoke `/connecting` once at flow start. Secondary flows must inherit that connection and must not run their own login bootstrap.
- Session-reuse-first gate (strict order):
  1. Validate existing DFM session in the current persistent browser context/profile.
  2. If invalid or expired, attempt token refresh in that same context/profile.
  3. If refresh fails, reopen the target org in the same context/profile and revalidate.
  4. Only if validation + refresh both fail may interactive auth/account picker run.
- Single-context guard: when a valid session exists, do not open a second browser window, browser context, or profile.
- Persistent profile/context requirement: keep one persistent DFM browser profile/context for all DFM work in this flow and any secondary flow.
- Org routing: preserve normal first-time login behavior; use US by default and perform required EU org handoff in the same persistent profile/context when EU routing is needed.
- Interactive-auth guardrail: interactive auth is allowed only after session validation and token refresh both fail; capture and report the exact reason.
- Required telemetry on every flow start (including secondary flows):
  - `auth_mode`: `reused` | `refreshed` | `interactive`
  - `dfm_profile_id`
  - `dfm_context_id`
  - `dfm_org`: `US` | `EU`
  - `interactive_reason` (required when `auth_mode=interactive`)


Purpose: Translate support case history into product improvement opportunities backed by real customer impact evidence. Support should become product signal, not merely a case-closing function.

Shared principles: Evidence before inference; distinguish observed facts from hypotheses. Identify evidence sources. Use confidence levels. Do not invent root cause, customer impact, product commitments, case history, or metrics. Prefer eliminating the cause of support demand when feasible.

Workflow:
1. Cluster cases by error, product area, failure mode, workflow, root cause, configuration, missing capability, customer confusion, troubleshooting path, repeated PG/IcM dependency, or repeated owner-discovery failure. Do not cluster only by case title.
2. Identify friction type: Product bug, Poor error messaging, Missing validation, Missing telemetry, UX confusion, Documentation problem, Configuration complexity, Missing self-service, Feature gap, Support-tooling gap, PG ownership/routing gap, or IcM/bug process gap.
3. Quantify impact where possible: number of cases, customers, severity distribution, total case age, engineer hours, IcMs, escalations, DSAT, repeat contacts, time to resolution, time spent finding the PG owner, number of support-engineer handoffs, and number of stale dependencies.
4. Propose product or process intervention.

Product/process distinction: Explicitly distinguish between Fix the product, Fix PG ownership/routing process, Improve support tooling, and Teach support how to deal with the broken product/process. When feasible, prefer eliminating the cause of support demand or owner-hunting.

Example owner-discovery opportunity:
Current experience: A support case is linked to a bug/IcM, but the actual PG owner or active fix owner is not visible in DFM, causing CSS to ping the support engineer or search Teams manually.
Support behavior: Engineer checks DFM, IcM, ADO, Teams, Standpoint, and peers to find who can give ETA/status.
Proposed process/product fix: Surface canonical PG owner, owning team, active action owner, last meaningful update, and customer-safe status directly in the case dependency panel.
Expected effect: Reduce stale follow-ups, shorten time to ETA, and prevent escalation caused by unclear ownership.

Output Product Opportunity: Problem pattern, affected workflow, evidence, customer impact, support impact, likely root friction, proposed product/process change, alternative self-service or tooling change, expected case deflection, expected engineering capacity returned, confidence, evidence sources.

Product opportunity score: Approximately Customer Frequency x Customer Impact x Support Cost x Fixability. Include assumptions and confidence.

Structured reusable fields: opportunityId, productArea, problemPattern, affectedWorkflow, frictionType, cases, customerCount, severityDistribution, totalCaseAgeDays, engineerHours, ownerDiscoveryHours, icmCount, escalationCount, dsatCount, proposedProductChange, proposedProcessChange, selfServiceAlternative, expectedDeflection, expectedCapacityReturnedHours, opportunityScore, confidence, evidenceSources, handoffSkill.

Guardrails: Do not overstate product causality from support data alone. Normalize and caveat patterns when incident spikes, adoption changes, feature exposure, or organizational routing issues may explain counts. If the output is intended for PG, make it constructive, evidence-backed, and customer-impact focused. Hand off to /pg-okr-dashboard for shared Support-PG tracking and OKRs. Hand off to /pg-owner-finder for individual blocked cases.
