---
name: "mitigated-watch"
description: "Handle Mitigated cases, including 48-hour stakeholder updates and twice-weekly ETA updates when pending bugfix. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill for Autoflow cases in Mitigated status, especially when the customer issue is mitigated but a bugfix, permanent fix, or ETA remains pending.

Before analysis, confirm Golden Connections are usable: DFM/OneSupport, Wikis, IcM, Outlook, and Teams.

Workflow:
1. Read all DFM/OneSupport case data, Teams conversations, and any linked IcM for current mitigation state, customer impact, bugfix status, ETA, and pending owner.
2. Determine whether a stakeholder follow-up is due. Cases must be updated every 48 hours when active customer/stakeholder status is needed.
3. If the issue is mitigated but pending a bugfix or permanent fix, create stakeholder updates twice a week with the latest ETA if available. If no ETA exists, say that clearly and identify the owner/path to obtain it.
4. Generate communication plans for customer, CSAM, CSA, and internal stakeholders depending on current need.
5. Draft warm professional DFM/Outlook-style HTML updates suitable for the DFM thread. Avoid attachments, inline images, screenshots, and Outlook safety-banner text.
6. Identify closure readiness separately from mitigation: do not recommend closure unless customer confirmation, risk, workaround permanence, and bugfix expectations are clear.

Do not send outbound communications without previewing recipients and exact content and receiving explicit user confirmation. After sends/drafts, verify Outlook state.
