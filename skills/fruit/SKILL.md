---
name: "fruit"
description: "Handle low-complexity support cases where active troubleshooting thought is not required, including waiting-state follow-ups and mitigated/pending-fix cadence updates. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill for Autoflow cases in Waiting for Confirmation, Waiting for Information, Mitigated, or other low-hanging cases where the next action is clear follow-up/cadence management rather than active technical analysis.

Speed rule for case work: Start with DFM/OneSupport in the authenticated Scout browser before broad Outlook/Teams searches. Use https://onesupport.crm.dynamics.com and in-browser Dynamics Web API fetches with credentials included for case details/timeline/email activities. If Playwright reports an Edge mcp-msedge profile conflict, quickly clear the stale Scout automation Edge profile and reconnect to DFM before falling back to slower M365-only searches.

Before analysis, confirm Golden Connections are usable: DFM/OneSupport, Wikis, IcM, Outlook, and Teams.

Workflow:
1. Read all relevant DFM/OneSupport case data, including case number, title, owner, status, customer/contact, timeline, last customer-facing update, SLA/entitlement notes, mitigation state, bugfix/permanent-fix status, ETA if any, and current blocker.
2. Check Teams conversations about the case and any linked IcM for the latest status.
3. Determine whether the case needs a follow-up based on cadence: customer/stakeholder cases must be updated every 48 hours unless the master follow-up cadence says otherwise.
4. For Mitigated cases, separate mitigation from closure readiness. Do not recommend closure unless customer confirmation, risk, workaround permanence, and bugfix expectations are clear.
5. If the issue is mitigated but pending a bugfix or permanent fix, prepare stakeholder updates twice a week with the latest ETA if available. If no ETA exists, say that clearly and identify the owner/path to obtain it.
6. Identify the relevant recipient: customer, CSAM, CSA, internal owner, or most active customer contact depending on the case need.
7. Draft a concise, warm, professional DFM/Outlook-style HTML follow-up. Include case number and case title when useful. Do not include attachments, inline images, screenshots, or Outlook safety-banner text.
8. Prefer replying from the DFM case/thread rather than sending standalone email so the update is tracked on the case timeline.
9. When appropriate, also draft a concise Teams ping to the most active customer contact using their email address, including case number, case title, and the requested next action.
10. Before sending any email, Teams message, reply, or forward, preview recipients and exact content to the user and wait for explicit confirmation.
11. After sending or drafting, verify Outlook state: Sent Items for sent messages and Drafts for drafts.

Do not merge contexts across different customers. Similar cases may be used only as internal pattern evidence unless the same customer/workstream relationship is verified.
