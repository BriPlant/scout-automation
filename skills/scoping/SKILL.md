---
name: "scoping"
description: "Handle intake, FQR, problem statement, 4 Ws, scope clarity, missing questions, action plan, and customer email plan for early lifecycle cases. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill for Autoflow cases in Initial Contact, Pending, or Identifying the Issue status, or whenever a support case needs intake quality review, FQR, problem statement validation, or scoping advice.

Speed rule for case work: Start with DFM/OneSupport in the authenticated Scout browser before broad Outlook/Teams searches. Use https://onesupport.crm.dynamics.com and in-browser Dynamics Web API fetches with credentials included for case details/timeline/email activities. If Playwright reports an Edge mcp-msedge profile conflict, quickly clear the stale Scout automation Edge profile and reconnect to DFM before falling back to slower M365-only searches.

Before analysis, confirm Golden Connections are usable: DFM/OneSupport, Wikis, IcM, Outlook, and Teams.

Workflow:
1. Read all DFM/OneSupport case data: case number, title, service, severity, status reason, customer, contact, owner, summary, timeline, problem description, impact, entitlement/SLA notes, current blocker, and existing troubleshooting or scoping.
2. Review Teams conversations about the case for the latest status and context.
3. Generate or quality-check the FQR: confirm it accurately captures the issue, impact, customer ask, current status, and next action.
4. Assess whether the problem statement is complete, specific, customer-impact based, and actionable.
5. Determine whether the 4 Ws are present: who is impacted, what is impacted, when the issue started/occurs, and where/environment/workload affected.
6. Generate the current known scope and separate confirmed facts from assumptions.
7. Identify unclear or missing scoping items and turn them into direct questions for the customer or internal owner.
8. Search DFM for past similar or exact-match cases. Use similar cases only as internal pattern evidence unless same customer/workstream relationship is explicitly verified.
9. Check relevant Wikis, Teams channels, and IcMs for known issue patterns, prerequisites, limitations, current incidents, escalation guidance, workarounds, and validated troubleshooting paths.
10. Produce a scoping/FQR recommendation with case summary, validated problem statement, scope gaps, known facts, assumptions, relevant similar-case patterns, risks, immediate next actions, and customer email plan.
11. If an outbound customer update is needed, draft warm professional DFM/Outlook-style HTML suitable for the DFM thread.

Do not merge unrelated customer contexts. Do not send outbound communications without previewing recipients and exact content and receiving explicit user confirmation.
