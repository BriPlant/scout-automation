---
name: "fqr"
description: "Generate quality FQR, problem statement, scoping review, and action plan for Initial Contact or Pending support cases. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill for Autoflow cases in Initial Contact or Pending status when the case needs a quality FQR, problem statement validation, scoping review, and initial action plan.

Before analysis, confirm Golden Connections are usable: DFM/OneSupport, Wikis, IcM, Outlook, and Teams.

Workflow:
1. Read all DFM/OneSupport case data: case number, title, service, severity, status reason, customer, contact, owner, summary, timeline, problem description, impact, entitlement/SLA notes, and any existing troubleshooting or scoping.
2. Assess whether the problem statement is complete, specific, customer-impact based, and actionable.
3. Check whether scope is clear and whether the 4 Ws are present: who is impacted, what is impacted, when it started/occurs, and where/environment or workload affected.
4. Search DFM for past similar or exact-match cases. Use similar cases only as internal pattern evidence unless same customer/workstream relationship is explicitly verified.
5. Check relevant Wikis, Teams channels/conversations, and IcMs for known issues, workarounds, current incidents, escalation guidance, and troubleshooting references.
6. Produce a quality FQR with: concise case summary, validated problem statement, scoped impact, known gaps, relevant evidence, similar-case patterns, likely path, risks, and immediate next actions.
7. Create a practical action plan for the engineer and a customer communication plan if customer contact is needed.
8. If key scoping items are unclear, list exact questions to ask the customer or internal owner.

Do not send outbound communications without previewing recipients and exact content and receiving explicit user confirmation.
