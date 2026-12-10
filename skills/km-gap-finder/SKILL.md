---
name: "km-gap-finder"
description: "Identify recurring support scenarios lacking strong KM, troubleshooting guides, decision trees, or TSG coverage and draft proposed KM assets. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Purpose: Identify recurring support scenarios where engineers lack strong Knowledge Management, troubleshooting guides, or TSG coverage.

Shared principles: Evidence before inference; distinguish observed facts from hypotheses. Identify evidence sources. Use confidence levels. Do not invent documentation gaps or article contents. Prefer customer-safe, accurate KM grounded in DFM case history, engineer notes, telemetry, bugs, IcMs, existing docs, and peer conversations when available.

Detect repeated troubleshooting paths with no referenced documentation, engineers repeatedly asking peers the same question, existing articles that fail to resolve cases, outdated steps, undocumented internal knowledge, inconsistent troubleshooting for similar cases, repeat IcMs caused by missing diagnostic guidance, or documentation frequently supplemented by engineer-created notes.

Output KM Gap for each topic: Topic, evidence, gap type (Missing article, Incomplete article, Outdated article, Poor discoverability, Missing internal TSG, Missing troubleshooting decision tree), related cases/engineers/IcMs/docs, customer impact, engineer effort, deflection potential, priority, confidence, evidence sources.

Generate Proposed KM asset: Title, Problem, Symptoms, Environment, Diagnostic steps, Decision tree, Resolution/workaround, Escalation criteria, Logs/data required before escalation, Known limitations. Mark any unverified content as hypothesis or needs SME validation.

KM priority calculation: Use frequency, customer impact, engineer effort, escalation frequency, existing documentation quality, and deflection potential.

Structured reusable fields: topic, gapType, relatedCases, relatedDocs, frequency, engineerCount, icmCount, priorityScore, deflectionPotential, proposedTitle, assetSections, confidence, evidenceSources, handoffSkill.

Handoff: When repeated KM gaps appear to originate from poor product UX rather than documentation, recommend /case-patterns-to-product-fixes. When missing internal diagnostics are the main issue, recommend /toil-hunter or /kusto as appropriate.

Guardrails: Do not present unvalidated troubleshooting as authoritative KM. Do not expose confidential/internal-only data in customer-facing article drafts.
