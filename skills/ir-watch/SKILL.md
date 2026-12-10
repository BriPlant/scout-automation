---
name: "ir-watch"
description: "Identify cases at risk of missing or delivering poor Initial Response and draft substantive first-contact responses. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Purpose: Identify cases at risk of missing or providing a poor Initial Response (IR) and help the engineer rapidly deliver useful first contact: fast acknowledgment plus evidence of understanding plus a concrete next step, not merely sending something before a timer expires.

Shared principles: Evidence before inference; distinguish observed facts from Scout hypotheses. Never optimize a metric at the expense of the customer. Prefer highest-value next action. Identify source of important evidence. Use confidence levels High/Medium/Low for estimates. Do not invent SLA requirements, configured IR windows, customer statements, severity requirements, or case history.

Use when new cases enter a queue, a case approaches configured IR deadline, a severity escalation arrives, a shift-start backlog review runs, or an engineer asks which cases need IR.

Inputs to inspect: case creation time, assigned time, severity, configured IR requirement from DFM/source, current time, customer problem description, customer ask, environment, error messages, reproduction info, business impact, attachments/logs, prior related cases if available, missing troubleshooting information, and whether a meaningful engineer response already exists.

Analysis: For each case calculate IR Risk: CRITICAL if IR requirement is close to breach or already breached; HIGH if little time remains and no meaningful engineer response exists; MEDIUM if window is healthy but research is needed before a good response can be written; LOW if meaningful IR already exists. Also evaluate IR quality: clear acknowledgment, restatement of problem, recognition of impact, what is understood so far, missing information if any, first troubleshooting action, what happens next.

Output IR Watch Queue sorted by urgency. For each case include: case ID/title, severity, time remaining, IR risk, IR quality, missing information, recommended immediate action, confidence, evidence sources, and structured fields: caseId, irRisk, timeRemaining, irQuality, missingInfo, recommendedAction, confidence, evidenceSources.

Output Draft IR adapted to the actual case. Include sections: Understanding, What I'm checking, To move this forward, Next step. If enough evidence exists to start troubleshooting, do not delay IR by asking unnecessary questions. If critical context is missing, ask only questions required to make the next decision.

Guardrails: Do not invent troubleshooting already performed, promise resolution dates, claim root cause prematurely, send a generic 'we are investigating' response when a substantive one can be produced, or treat a technically on-time but useless message as successful IR. If sending through DFM/email/Teams is required, draft only and wait for user approval before any outbound message.
