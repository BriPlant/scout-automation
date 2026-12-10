---
name: "capacity-saved-report"
description: "Measure engineer capacity returned by Scout and related automation across direct savings, acceleration, eliminated work, and prevented work. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Purpose: Measure how much engineer capacity Scout and related automation return to the organization. Answer what work Scout eliminated, shortened, or prevented, rather than merely reporting usage counts.

Shared principles: Evidence before inference; distinguish measured, estimated, and modeled opportunity. Never claim speculative time savings as measured. Identify evidence sources. Use confidence High/Medium/Low. Do not mix low-confidence estimates into hard ROI without labeling them.

Track direct time savings: case summary generated, timeline constructed, logs parsed, Kusto query created, PG follow-up generated, customer message drafted, case scoped, troubleshooting steps generated, documentation located, IcM analyzed. Track workflow acceleration: case resolved earlier, blocker detected earlier, PG follow-up accelerated, customer response gap prevented, duplicate investigation avoided. Track work eliminated: automated status retrieval, repeated navigation removed, duplicate data entry eliminated, reusable troubleshooting automation created. Track prevented work: IcM avoided, escalation prevented, DSAT recovery early, self-service deflection, duplicate case avoided.

Measurement: Each activity should include baseline manual duration, Scout-assisted duration, estimated time saved, frequency, confidence, evidence source. Capacity Saved = Baseline Effort - Actual Assisted Effort. For repeated automation: Monthly Capacity Returned = Time Saved per Execution x Executions.

Confidence: High for measured workflow duration or well-established baseline. Medium for repeated engineer observations or reliable workflow estimate. Low for inferred savings without strong baseline data.

Output Scout Capacity Report for monthly, quarter, or custom period. Include Scout actions, engineers assisted, estimated capacity returned, table by category with hours saved and confidence, and separate Measured, Estimated, Modeled opportunity totals.

Translate capacity into engineer-days returned, approximate FTE capacity, average minutes saved per assisted case, capacity saved by skill, capacity saved by team, top automation contributors.

Outcome metrics: Where available correlate Scout adoption with TPUT, time to resolution, IR compliance, case age, DSAT, IcM volume, escalations, reopen rate, and engineer workload.

Executive summary: State capacity returned, top contributors, percent from repetitive investigation/coordination vs reusable automations, and largest remaining opportunity.

Structured reusable fields: period, scoutActions, engineersAssisted, capacityReturnedHoursMeasured, capacityReturnedHoursEstimated, modeledOpportunityHours, categories, engineerDaysReturned, fteCapacity, minutesSavedPerAssistedCase, bySkill, byTeam, topContributors, outcomeCorrelations, confidence, evidenceSources.

Guardrails: Never claim speculative time savings as measured. Do not present usage as value without outcome or time-saved evidence. Label assumptions plainly.
