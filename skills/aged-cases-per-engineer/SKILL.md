---
name: "aged-cases-per-engineer"
description: "Deep-dive an engineer's aged support cases using DFM as the source of truth and produce an engineer-named HTML dashboard with status, blocker, next action, and ready-to-send templates. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill when the user provides an engineer name and a list of aged support case IDs and asks for a deep dive, dashboard, case status, blockers, close plan, follow-up templates, or similar aged-case review.

Non-negotiable source-of-truth rule:
- DFM / OneSupport case data is the primary source of truth above all other sources for every case review.
- Use Outlook, Teams, IcM, PG threads, Wikis/TSGs, previous dashboards, and WorkIQ as backup/context only. If those sources conflict with DFM, trust DFM and call out the conflict.
- The Edge account/session needed for DFM access must always be brplant@techsupport.microsoft.com.
- If DFM cannot be accessed, explicitly state that the case status is blocked on DFM access and do not claim 100% accurate status from backup sources alone.

Required workflow:
1. Parse the engineer name and case IDs. Create the output dashboard filename from the engineer/dashboard name the user requests; if not specified, use the engineer's name in a short safe form, e.g. Mr.Jones.html for Kyle Jones.
2. Connect to DFM/OneSupport first using Edge signed in as brplant@techsupport.microsoft.com. Pull each case's live record: case number, title, customer, severity, owner, state/status reason, status summary/title line, last contact (LC), next contact (NC), IcM, status notes/timeline, activities, emails, file uploads/attachments, collaboration/transfer status, PG/IcM references, and modified date.
3. For Troubleshooting/Identifying/technical cases, inspect DFM timeline and any uploaded files/logs/DTM/Nebula links before writing recommendations. If DTM/Nebula blocks access, state exactly what was blocked and make the next action obtain file/SR ownership or have the current owner review the files. Do not pretend logs were reviewed.
4. Use backup sources only after DFM: Outlook for customer/engineer email bodies, Teams for internal threads/swarming/JIT, IcM/PG for product dependencies, Wikis/TSGs/Learn links for troubleshooting paths, and prior dashboards only as historical hints.
5. For each case, determine the accurate current status and a close-driving action. Classify blocker owner as CUSTOMER, ENGINEER, PG/IcM, CSAM/TAM/CX/account team, MANAGER/TA, internal collaboration/routing, or DFM/data-access gap.
6. Generate a detailed, warm, professional next-action template. If the action is customer follow-up, identify who is blocking progression and write a case-specific customer-safe message referencing the actual issue/status/last interaction and a clear closure path. If the action is PG/IcM/internal/manager, write a targeted internal ask, not a customer email.
7. For troubleshooting cases, include relevant Microsoft Learn links and internal Wiki/TSG search links with precise search terms. Recommendations must be case-specific and based on reviewed DFM evidence; never use generic wording like 'review timeline,' 'continue troubleshooting,' or 'ask for logs' without exact evidence and exact ask.
8. Build a self-contained HTML dashboard using the Clawpilot theme variables. Include search/filter UI and one card per case.

Required dashboard fields per case:
- Case number and DFM link
- Engineer
- Customer
- Severity
- DFM status/current status one-liner
- Blocker
- Who is blocking progression
- Next action
- Next action template
- Evidence used, clearly separating DFM evidence from backup-source evidence
- Uploaded files/logs/DTM status when applicable
- Relevant Wiki/TSG/Microsoft links when troubleshooting
- Confidence level and exact data gaps

Quality rules:
- Do not invent missing titles, owners, statuses, customer asks, PG owners, or technical conclusions.
- If full DFM timeline/details are unavailable, mark the case as blocked on DFM access/details and state the exact missing data.
- DFM has priority over all backup data.
- Output the finished dashboard as an HTML file in the workspace and verify it contains every requested case ID.
