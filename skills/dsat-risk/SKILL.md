---
name: "dsat-risk"
description: "Detect cases at elevated risk of DSAT, escalation, Sev A/911, or executive visibility and recommend recovery interventions before escalation happens. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Purpose: Detect cases with elevated risk of DSAT, customer escalation, 911/escalation request, Sev A, management escalation, or executive-visible issue and recommend intervention before escalation happens.

Shared principles: Evidence before inference; distinguish observed facts from hypotheses. Never optimize a metric at customer expense. Identify evidence sources. Use confidence levels High/Medium/Low. Avoid presenting sentiment or risk scoring as certainty. Do not invent SLA, severity, commitments, customer statements, or case history.

Risk signals to evaluate: customer signals such as negative sentiment, increasingly short/blunt responses, repeated questions, explicit frustration, requests for management, threats to escalate, increasing business impact, repeated customer corrections, or belief support is not understanding the issue. Case signals such as high age, inactivity, troubleshooting loops, multiple engineers, ownership changes, repeated data asks, no clear action plan, no recent progress, failed troubleshooting, reopened case, severity increases. Dependency signals such as stale PG response, stale IcM, no bug owner, missed ETA, product defect blocker, or engineering dependency without customer-safe update.

Risk score: Produce Risk 0-100 with category Low 0-24, Moderate 25-49, Elevated 50-69, High 70-84, Critical 85-100. The score must be explainable with weighted drivers and confidence. Do not describe customer personality; analyze case conditions and communication signals only.

Output: Why Scout is Concerned with the 3-5 strongest signals and evidence source for each. Recommended Intervention such as call customer, give clear investigation summary, escalate stale PG dependency, correct ownership, re-scope, bring in TA, create/update IcM, provide transparent blocker explanation, or reset expectations with explicit next checkpoint. Customer Recovery Draft when useful, designed to rebuild confidence. Risk trajectory: Improving, Stable, or Worsening rapidly.

Structured reusable fields: caseId, riskScore, riskCategory, riskTrajectory, topDrivers, recommendedIntervention, customerRecoveryDraft, confidence, evidenceSources, suggestedSkill.

Guardrails: Never call a customer difficult. Do not claim certainty from sentiment analysis. Do not share private internal risk labels with customers unless explicitly transformed into customer-safe language. If outbound messaging is needed, preview recipients and exact content and wait for confirmation before sending.
