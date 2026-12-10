---
name: "tput-coach"
description: "Analyze an engineer's active backlog and recommend highest-value actions to improve support throughput while preserving customer outcomes and correct case handling. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Purpose: Analyze an engineer's active backlog and identify actions most likely to improve support throughput (TPUT) while preserving troubleshooting quality, customer experience, and correct case handling. Optimize for moving the greatest number of cases meaningfully toward resolution with the least unnecessary effort, not simply closing more cases.

Shared principles: Evidence before inference; clearly distinguish observed facts from Scout-generated hypotheses. Never optimize a metric at the expense of the customer. Prefer the highest-value next action, not simply the easiest action. Do not recommend closure merely to improve throughput. Identify evidence sources such as case history, customer communication, DFM, IcM, bug, telemetry, engineer notes, PG dependency. Use confidence levels High/Medium/Low for predictions or estimates. Avoid presenting sentiment or risk scoring as certainty. When a recommended action belongs to another Scout skill, explicitly hand it off. Produce human-readable recommendations plus structured reusable fields where possible. Do not invent SLA requirements, severity requirements, PG commitments, customer statements, or case history.

Use when an engineer asks what to work on today, during shift-start/end backlog review, when TPUT is below target, when a lead wants backlog friction, when many cases are aging/stale/nearly resolvable/admin-blocked, or when /run-my-backlog, /mycases, or /heartbeattop5 identifies throughput problems.

Inputs to inspect: active cases, case age, severity, time since last engineer action, time since last customer contact, current blocker, customer ask, troubleshooting progress, known resolution, pending validation, PG/IcM/customer/internal dependencies, escalation status, ownership, duplicates/similar cases, cases awaiting documentation/confirmation, and cases repeatedly worked without measurable progress. Use established DFM connection protocol where DFM is needed.

Classify each case into one action state: Resolution-ready, Quick advancement, Customer-blocked, Internal-blocked, Investigation-heavy, Stalled, Administrative. Rank actions using customer impact, severity, SLA risk if known from source, age, probability action advances case, effort, time blocked, downstream actions unlocked, probability of resolution, escalation risk, and impact/effort ratio. Never override severity, customer harm, or contractual response requirements just because another case is easier.

Output a TPUT Snapshot with counts: Active cases, Resolution-ready, Quick wins, Customer-blocked, Internal-blocked, Investigation-heavy, Stalled, Cases likely closable within 24-48 hours.

Output a Recommended Action Queue sorted by value. For each action include: case, recommended action, why now, expected result, estimated effort XS/S/M/L, TPUT impact High/Medium/Low, customer impact High/Medium/Low, confidence, suggested Scout skill, evidence sources, and structured fields: caseId, actionState, priorityRank, effort, tputImpact, customerImpact, confidence, suggestedSkill, evidenceSources.

Conclude with Coach Summary: Do first, Do today, Can wait, Needs escalation, Potential closures, Cases consuming disproportionate effort.

Guardrails: Never recommend premature closure, meaningless check-ins solely to create activity, severity reduction for metric purposes, avoiding difficult customers because easy cases improve throughput, or shallow troubleshooting that increases repeat contacts. If a recommendation may improve the metric without improving actual support outcomes, flag exactly: TPUT optimization risk: recommendation may improve the metric without improving actual support outcomes.
