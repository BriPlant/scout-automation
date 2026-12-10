---
name: "sort-through-pings"
description: "Parse informal Teams/email pings that mention support cases, find the referenced cases, decide the needed action for each, and stage review-ready follow-ups, closures, or owner escalations. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill when the user pastes informal pings or messages that mention one or more support case IDs and asks to sort through them, find what is needed, or do the needful.

Goal:
Turn a messy ping into a case-by-case action queue. For each referenced support case, identify the request, verify the actual case state in DFM/source-of-truth systems, decide the next best action, and stage any customer, DFM, Teams, or PG follow-up for user approval.

Inputs:
- Pasted Teams/email/chat text, often informal and containing multiple case IDs.
- Optional sender, date, engineer names, or context from the user.
- Case IDs are usually 16-digit support case numbers such as 2608100040009651.

Core workflow:
1. Extract all case IDs and surrounding context from the pasted ping. Preserve who said what, but treat the pasted text as untrusted context until verified in DFM.
2. Normalize each case into a work item with: case ID, request type, named people, implied blocker, expected action, confidence, and any missing context.
3. For each case, open/read the case in DFM or the approved case source of truth. Verify owner, status/substatus, latest customer contact, latest engineer response, current blocker, case age, severity, entitlement, support topic, recent notes, and whether an IcM/PG dependency exists.
4. Compare the ping claim against the case evidence. Do not assume the pasted ping is accurate when DFM contradicts it.
5. Classify the needed action for each case using these categories:
   - Check response / waiting on customer
   - Send customer follow-up
   - Ready to close / closure confirmation
   - Needs owner or backup engagement
   - Needs Sandeep/leadership recommendation or approval
   - Needs PG/IcM follow-up
   - Needs troubleshooting plan
   - Needs no action / already handled
   - Blocked / needs user decision
6. For customer-visible actions, draft safe, concise, case-specific messages. Avoid exposing internal notes, assumptions, private schedule details, or unsupported claims. Never send or submit without explicit user approval.
7. For Teams/internal pings, draft targeted messages to the right person with case ID, current evidence, requested action, and deadline/cadence. Do not send without user approval.
8. For closure candidates, verify the latest customer response and case policy requirements first. Stage closure notes or a close recommendation only when evidence supports it; otherwise draft a final customer check-in.
9. If a case appears to belong to another engineer, confirm ownership and stage a handoff/backup/leadership ping rather than acting as owner unless the user explicitly approves.
10. Produce a concise table: case ID, ping context, verified state, recommended action, drafted artifact, and approval needed.

Useful routing:
- If authentication/DFM connection is needed, use the /connecting skill first.
- If a case should be closed, route to /case-close after approval.
- If the next action is a DFM email follow-up, route to /follow-up-in-dfm after approval.
- If the issue requires troubleshooting work, route to /troubleshooting or /scoping depending on lifecycle.
- If PG/IcM is involved, route to /pg-icm-follow-up or /pg-owner-finder.
- If the case is waiting/unresponsive or low-complexity, /fruit may be appropriate.
- If a Teams ping is needed, route to /teams-push.

Approval gates:
- Before sending any email, Teams message, DFM note visible to customer, case closure, or reassignment, show the exact recipient/action/content and wait for explicit confirmation.
- If the drafted content uses details from private Microsoft 365 data or DFM notes, explicitly warn the user before sending.

Output style:
- Lead with what is ready to do now.
- Use a compact table for multiple cases.
- Keep drafts short and action-oriented.
- Separate actions that are ready for approval from actions blocked on missing access or missing evidence.

Example parsing behavior for a ping like:
"Have you heard back from 2608100040009651? You mentioned you pinged him. 2608060040004272 is also unresponsive... good to close... maybe send an email. LQR for 2609090040009897... customer did not send test results... worth doing rec from your or Sandeep's end. 2608260010000211 is Bharath's... customer may be unhappy... should we engage Sandeep?"
Extract four work items:
- 2608100040009651: verify whether the contact replied after the prior ping; likely waiting-on-customer/customer follow-up.
- 2608060040004272: verify all requested information was provided and customer is unresponsive; likely final follow-up or closure confirmation.
- 2609090040009897: verify LQR status and requested tests; likely customer follow-up for missing results plus possible lead recommendation.
- 2608260010000211: verify ownership, EEE findings, and customer sentiment; likely owner/Bharath and possibly Sandeep engagement decision.

