---
name: "pg-okr-dashboard"
description: "Create a Support-to-Product accountability view for PG dependencies, stale bugs/IcMs, repeat escalation themes, deflectable IcMs, and OKR candidates. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Purpose: Turn support escalation data into a shared Support <-> Product Group accountability view that tracks where product dependencies consume support capacity or create recurring customer impact.

Shared principles: Evidence before inference; distinguish observed facts from hypotheses. Identify evidence sources. Use confidence levels. Do not characterize PG performance based only on raw case counts. Normalize where possible for customer usage, product adoption, severity, feature exposure, and incident spikes. Do not invent PG commitments, bug status, IcM details, or customer impact.

Track open PG dependencies: bugs, IcMs, investigations, feature gaps, known issues, engineering asks, and unresolved PG-owner discovery gaps.

Track staleness: days since PG response, days since meaningful engineering update, days spent identifying the actual PG owner, missed expected checkpoints, and cases where support is blocked because the owning PG person/team is unclear.

Track escalation patterns: repeat IcMs for similar issue, multiple support cases against one bug, multiple customers blocked by same product behavior, repeated Sev escalations, and repeated support-engineer loops where CSS is searching for the correct PG contact.

Track deflectable/process-fix opportunities. Identify IcMs or PG follow-ups that likely could have been avoided with better diagnostics, documentation, product self-service, clearer ownership metadata, better bug/IcM routing, better error messaging, surfaced telemetry, or Scout automation.

Output PG Health Summary: cases currently PG-blocked, customers affected, high-severity dependencies, stale bugs, stale IcMs, unresolved owner gaps, repeat escalation themes, estimated support hours consumed, potentially deflectable IcMs, confidence, and evidence sources.

Output Top PG Actions Needed. For each: action title, evidence, cases/customers affected, related bugs/IcMs if available, support hours, severity/escalation pattern, owner-discovery friction if any, recommended PG action, expected support impact, confidence, and customer-safe summary.

Output OKR candidates. Include KRs that reduce PG dependency toil, such as: reduce related IcMs, reduce average time to identify PG owner, ensure top product-area bugs have clear owning team/person, publish/update troubleshooting coverage, reduce time to engineering response, or reduce repeat escalation themes.

Structured reusable fields: dependencyId, productArea, pattern, casesAffected, customersAffected, highSeverityCount, staleDays, ownerDiscoveryDays, ownerDiscoveryStatus, estimatedSupportHours, deflectableIcmCount, recommendedPGAction, okrObjective, keyResults, confidence, evidenceSources.

Guardrails: Do not blame PG. Present a shared accountability view oriented around customer impact and capacity recovery. Do not treat missing PG ownership as a support-engineer performance issue unless evidence shows support failed to complete a support-owned prerequisite. If patterns indicate broader product improvements, hand off to /case-patterns-to-product-fixes. If documentation would deflect demand, hand off to /km-gap-finder. If owner discovery is unclear for individual cases, hand off to /pg-owner-finder.
