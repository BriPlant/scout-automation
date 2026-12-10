---
name: "oof-assign"
description: "Assign OOF support cases to backups using DFM case deep-dive status, product skill fit, current caseload caps, GCC entitlement, and TA routing rules. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill when the user says OOF assign, OOF assignment, out-of-office case assignment, backup assignment, or provides case lists for engineers who are out of office and asks who should take each case.

Goal:
Assign each out-of-office support case to the best backup owner using live DFM/OneSupport case status, required skill, current backup caseload, GCC entitlement, historical ownership, and TA/waiting-confirmation routing rules.

Required related workflows/skills:
- Use /connecting first for any DFM, OneSupport, Dynamics, or Dataverse-backed case read.
- If a case cannot be opened/read due to missing DFM/DTM/SR access, use /auto-jit immediately for that case or batch, then retry the DFM deep dive.
- For EU or `141`/`142` cases: US `Case not found` is not final. Use /connecting's EU flow: open https://eudfm.crm4.dynamics.com/main.aspx, explicitly select the support identity, wait for EU Web API readiness, then query/JIT in EU. Do not make a final assignment from Outlook/Teams only when EU DFM can still be authenticated.
- Use case deep-dive logic before final assignment: read DFM case metadata, title, product/workload, owner, severity, entitlement, customer/GCC signal, status, current blocker, latest customer-facing update, internal notes, linked IcM/ADO/PG items, and last meaningful action.
- Use /troubleshooting logic for cases needing active technical investigation or customer trace/data review.
- Use /fruit logic for Waiting for Confirmation, Waiting for Information, mitigated, by-design, pending customer testing, or other low-complexity cadence/follow-up cases.
- Use /pg-icm-follow-up or /icm-dive logic for cases blocked on PG, IcM, documentation, bug, or engineering ETA.
- Use /follow-up-in-dfm only after the user approves any drafted customer or stakeholder outbound message.

Hard quality gates:
1. Never output "Not provided", "unknown", or similar as Current status in the final assignment table for a DFM case. If DFM status cannot be read after correct US/EU auth and JIT attempts, stop and report the access/JIT blocker instead of pretending the assignment is complete.
2. Before assigning each case, verify at least: case title/product, current status/status reason, owner or prior owner if available, GCC/entitlement signal, and latest meaningful blocker/action.
3. If DFM is unavailable after /connecting and /auto-jit attempts, produce an access-blocked table with case ID, attempted org/account, JIT/access result, and exact next step; do not make backup assignments from stale or missing status.
4. Use user-provided status/comments and Outlook/Teams only as supporting hints. Replace or confirm them with DFM status before finalizing assignments.

Assignment rules:
1. Never assign a case to a backup whose resulting active caseload would exceed 15 cases unless the user explicitly overrides.
2. GCC cases must only go to GCC-entitled reps. If only one GCC-entitled rep is available, assign GCC cases there until the 15-case cap would be exceeded; otherwise flag as blocked and ask for another GCC-entitled backup.
3. If the user says a case used to belong to a specific rep, return it to that rep when they are available and the assignment would not violate GCC/caseload constraints. Brittany's standing rule: any cases that used to belong to Karly or Anna should go back to those reps now, when eligible.
4. Waiting for Confirmation cases normally route to the TA. If Brittany/the primary TA is out, route Waiting for Confirmation cases to the alternate TAs the user names. For this flow, the alternate TAs are Brad, Ganesh, and Arjun unless the user gives a different list.
5. Exclude Ansuja Varghese from Power BI/Fabric OOF backup assignment because she is SQL BI. Only consider her when the case is explicitly SQL BI-scope and the user confirms she should be included.
6. Prefer the lowest current caseload among equally skilled eligible backups.
7. Prefer skill match over pure load balancing, but do not break the 15-case cap or GCC requirement.
8. Prioritize urgent, stale, high-severity, telemetry-expiring, or active-troubleshooting cases ahead of simple cadence cases.
9. When a case is confirmed to be formerly owned by Karly or Anna, route it back to that rep if eligible even if another backup has lower load.

Output format:
Return a table with exactly these columns unless the user asks otherwise:
- Case ID
- Back up name
- Current status
- Next actions
- GCC

Do not send emails, Teams messages, DFM notes, reassignment requests, or case updates without previewing the exact content and receiving explicit user confirmation.
