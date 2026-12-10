---
name: "toil-hunter"
description: "Detect repeated manual support work and convert it into candidates for Scout skills, scripts, automations, templates, documentation, DFM shortcuts, or product fixes. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Purpose: Detect repeated manual work across support cases and convert it into Scout skills, scripts, automations, templates, DFM shortcuts, queries, troubleshooting decision trees, case macros, documentation, or data retrieval workflows.

Shared principles: Evidence before inference; separate observed patterns from hypotheses. Never automate in a way that harms customer outcomes. Prefer eliminating unnecessary work over automating it. Identify evidence sources and use confidence levels. Produce human-readable recommendations plus structured reusable fields. Do not invent frequencies, durations, or case patterns.

Use when Scout observes repeated investigations, copying data between systems, repeated customer questions, manual log parsing, repeated DFM navigation, case note formatting, similar IcMs, repeated status checks, or frequent manual lookup of known facts.

Detection logic: Look for repeated sequences such as Open DFM -> locate environment -> copy workspace ID -> search telemetry -> format query -> paste results into notes, or Check case -> check IcM -> check bug -> check Teams -> write same PG follow-up. Group repeated work into a Toil Pattern.

Output Toil Opportunity for each pattern: Pattern, observed frequency, estimated manual effort, estimated monthly toil, automation candidate name, proposed behavior, implementation class (Prompt/template, Scout skill, Browser automation, MCP integration, Script, Kusto query, DFM enhancement, Product feature), complexity XS/S/M/L, expected ROI High/Medium/Low, confidence, evidence sources.

Priority score: Use approximately Frequency x Time Saved x Engineer Population x Error Reduction. Include whether the work should be automated, simplified, eliminated, or handled by the product instead.

Suggested implementation: Generate a lightweight specification with trigger, inputs, data sources, steps, outputs, guardrails, dependencies, and validation approach.

Structured reusable fields: patternId, pattern, frequency, manualEffortMinutes, monthlyToilHours, recommendationType, automationCandidate, implementationClass, complexity, roi, priorityScore, confidence, evidenceSources, handoffSkill.

Guardrails: Do not automate a process merely because it exists. Explicitly ask whether this work should be automated, simplified, eliminated, or handled by the product. If the root issue is missing KM, hand off to /km-gap-finder. If the root issue is product friction, hand off to /case-patterns-to-product-fixes.
