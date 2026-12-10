---
name: "run-my-backlog"
description: "Process a provided DFM support-case backlog from oldest to newest, decide which pending cases need action today, and prepare approval-gated next actions toward closure. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


When the user says "Run my backlog", process the case list they provide from oldest to newest. Case IDs in the list may be given newest-to-oldest; determine oldest by case age/date and start with the oldest case, then iterate toward the newest.

Purpose:
- Run through all provided pending cases and decide whether each case needs action today.
- If action is needed today, make the next action ready for Brittany as final approver.
- If no action is needed today, record why and move to the next case.
- Prioritize customer satisfaction, case closure readiness, clean ownership, and low-friction follow-through.

Connection and identity context:
- Use /connecting as needed to establish or reuse the dedicated DFM/Dataverse connection.
- DFM uses the support identity brplant@techsupport.com in Microsoft Edge profile "DFM-Support"; if Edge reverts, it may appear as Profile 3.
- IcM, Wikis, Teams, Outlook, Standpoint, and Azure DevOps/dev.azure.com bugs use the corpnet identity brplant@microsoft.com.
- Use the available Scout, WorkIQ, browser, Teams, Outlook, DFM, IcM, ADO, Standpoint, and Wiki connections rather than asking for credentials unless access is blocked.

Per-case workflow:
1. Open/query the case in DFM as source of truth. Capture case status, internal title, owner, severity, age, support state, customer context, latest customer/email activity, latest internal notes, blockers, next action owner, SLA/risk signals, IcM/PG links, ADO bug/work-item links, Standpoint links, and closure readiness.
2. Before generating any customer-facing template, follow-up, or email action, check the internal case title for "NOAUTO". If present, do not generate customer email templates, follow-ups, or send/stage customer emails for that case; summarize internal next actions only.
3. Decide whether the case needs action today using proper case follow-up protocol. Consider staleness since last customer touch, commitments due today/overdue, customer waiting state, severity/SLA risk, blocker age, pending customer response, closure opportunity, PG/IcM/ADO idle time, and whether a cadence update is due. Do not create unnecessary follow-ups when the case is current, waiting appropriately, or has no meaningful update due today.
4. Apply follow-up cadence rules before skipping a case:
   - If Microsoft sent a substantive follow-up and the customer has not responded within 2 calendar days, generate an appropriate customer follow-up unless anyone on the customer chain explicitly requested that Microsoft wait until a specific future date/time. If a wait-until date exists, surface the date/requestor and do not follow up before that date.
   - If anyone on the customer chain asked Microsoft a question, provided requested data, or requested something in the last 24 hours and Microsoft has not responded after that ask, action is needed today. Draft the response or next-step follow-up; do not treat the case as current just because the ask is less than 24 hours old.
   - For PG/IcM follow-ups, use the relevant support-case skills and sources to identify the next-action owner before drafting. Prefer /pg-icm-follow-up and/or /icm-dive, and check DFM, IcM, Standpoint, linked Azure DevOps/dev.azure.com bugs, Teams, and available engineering links for the current ETA, relevant bug URL, PG owner/contact, and concrete next ask. If ownership/ETA cannot be found, draft a targeted internal ask to find the PG owner or ETA rather than inventing one.
   - If DFM notes/timeline mention ADO bug IDs or dev.azure.com links, open each linked bug with the corp account before deciding the owner. Inspect current state, assigned-to/owner, latest comments/discussion, last changed date, release/fix vehicle, and ETA. If the bug status is stale or the ETA is missing, route the primary internal ask to the PG bug owner or active PG commenter discussing the fix, not the support engineer. Keep the support engineer included only for awareness when useful.
   - If multiple bugs are linked to the case, check all of them and identify which one controls the customer ask or release timing before drafting any internal or customer update.
5. Identify the next action owner: Brittany, the assigned case owner/engineer, customer, product group, IcM owner, ADO bug owner, active PG commenter, support leadership, or another named internal stakeholder. Use DFM notes, email history, IcM fields, ADO bug history, Standpoint, Teams context, and Wiki/process guidance as needed. Do not default PG/ETA questions to the support engineer when the linked engineering artifact shows the real PG owner/contact.
6. Select the most relevant existing support-case skill/flow per case:
   - /scoping for intake, FQR, missing problem statement, unclear scope, 4 Ws, or early lifecycle cases.
   - /troubleshooting for active troubleshooting cases needing investigation steps or customer data collection.
   - /fruit for low-complexity waiting-state follow-ups, mitigated/pending-fix cadence, or routine closure nudges.
   - /icm-dive for cases with IcM/PG dependency to classify cadence-only vs active-blocked, verify owner/ETA/status, and decide escalation/follow-up.
   - /pg-icm-follow-up for Waiting for Product Team cases, PG idle follow-ups, IcM/ADO status checks, or customer cadence related to PG dependency.
   - /case-close for closure-ready cases needing archive summary fields, symptom/root-cause classification, or Resolve case preparation.
   - /sev-a-validation for active Severity A cases.
   - /follow-up-in-dfm when a DFM email-chain customer follow-up should be staged.
7. If the needed follow-up is customer-facing, draft the exact email in this chat first for Brittany to review and approve. Use clean HTML-ready language, case-tracking-friendly subject, and concise customer-satisfaction-focused tone. When Brittany sends support-case follow-up emails, CC the main case owner plus the supportmail tracking alias when applicable. Never sign as another person. After approval, use the available email/DFM workflow to send or stage it as appropriate.
8. If the needed follow-up is internal, do not send an email by default. Draft a Teams ping for Brittany to review and approve, addressed to the relevant stakeholder(s), with a concise ask, case ID, blocker/impact, needed action, and due date/urgency. Use Teams after approval.
9. If the case needs an IcM/ADO update, use known IcM/PG follow-up protocol: verify current IcM state, ADO bug state, owner, latest update, ETA, mitigation/fix status, customer impact, and whether the IcM or bug has gone idle. Draft the internal PG/IcM/ADO owner ping if ownership/action is unclear or stale; draft a customer cadence update only if appropriate and meaningful.
10. For any outbound or DFM-visible content, preview exact recipients and exact content to Brittany and wait for explicit confirmation before sending, replying, forwarding, posting, or saving a DFM-visible draft. If the content references private calendar/email/file/chat data, explicitly warn before sending.
11. Continue case-by-case until the backlog is complete or Brittany stops the run. Maintain a concise running status with: case ID, order/age, action-needed-today decision, reason, current state, blocker, next action owner, prepared action, and approval needed.

Output format while running:
- Start with the oldest case.
- For each case, report only the decision and practical next action details needed for Brittany to approve or understand the skip.
- Separate cases that need approval from cases that need no action today.
- Do not stop after one case unless approval is required before proceeding or the user explicitly asks to pause.

If the user provides only a case list and says to wait, acknowledge and do not start processing until instructed.
