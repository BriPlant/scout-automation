---
name: "coaching"
description: "Analyze an engineer's support cases and produce targeted coaching on backlog health, strengths, gaps, difficult work patterns, and concrete improvement actions. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill when the user asks for coaching, rep coaching, engineer backlog coaching, case quality review, or asks to assess an engineer's cases by case IDs.

Goal:
Produce a targeted, real, hands-on coaching plan for an engineer based on the actual case details the user provides. Focus on helping the engineer maintain a healthy backlog, improve case execution, and build sustainable operating habits for this organization.

Inputs:
- Engineer/rep name if provided.
- Case IDs/case numbers provided by the user.
- Any manager context, team expectations, known support workflow, severity/age/SLA/PG/customer constraints, and follow-up cadence provided by the user.

Required approach:
1. Gather evidence from each case before drawing conclusions. For each case, inspect relevant case details such as current status, age, severity, owner, customer impact, summary/problem statement, latest customer and engineer updates, action plan, next step, blockers, escalation/PG/ICM status, due dates, handoff notes, and closure readiness.
2. Do not merge or conflate cases across different customers or workstreams. Use similar cases only as pattern evidence, not as duplicate/parent/closure basis unless the relationship is explicitly verified.
3. Separate evidence from interpretation. When giving coaching, cite the case IDs or case clusters that support the observation.
4. Look for strengths as well as gaps. Call out what the engineer is doing well so coaching is balanced and credible.
5. Identify what appears hard for the engineer: scoping, status hygiene, customer communication, escalation strategy, case aging, technical troubleshooting, evidence collection, follow-through, duplicate handling, closure readiness, prioritization, or backlog load.
6. Translate every gap into a practical coaching behavior. Avoid generic advice. Give specific scripts, checklist items, rhythms, templates, examples, or working agreements the engineer can use immediately.
7. Prioritize actions by impact. Separate urgent backlog-health actions from development coaching.
8. Protect private and customer data. Do not include confidential customer details in outbound messages. In coaching summaries, include only the minimum details needed for the manager/user to act.

Output format:
- Snapshot: total cases reviewed, case groupings by health/risk if available, and top 3 themes.
- Strengths: 2-5 evidence-backed strengths.
- Gaps/risks: 3-7 evidence-backed gaps, each with case examples and why it matters.
- What's hard for the engineer: concise diagnosis of likely friction points based on patterns.
- Directed coaching plan: specific manager actions for the next 1:1, including questions to ask, examples to review, and what good looks like.
- Backlog health operating system: daily/weekly rhythm, triage rules, case-note hygiene, customer follow-up rules, escalation rules, and closure criteria.
- Hands-on tips/coping strategies: practical tools such as batching updates, 15-minute reset, escalation decision tree, customer update snippets, parking lot for blockers, WIP limits, and end-of-day closeout.
- 30/60/90-day plan: measurable outcomes and behaviors to check.
- Manager follow-up: how to inspect progress without micromanaging.

Tone:
Be direct, constructive, and supportive. The plan should feel like a real coaching guide a technical manager can use, not a generic performance review. Avoid shaming language. Optimize for clarity, confidence, and practical next steps.
