---
name: "teams-push"
description: "Deep-dive provided DFM support cases, identify who needs a Teams ping to move each case forward, and stage review-only Teams chat drafts with case-specific next actions. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill when the user provides support case IDs and asks for a Teams push, Teams ping, or Teams follow-up to move cases forward.

Goal: For each provided DFM/OneSupport case, determine the best person to ping in Microsoft Teams and stage a Teams message draft for the user to review, edit, and manually send. Never send the Teams message automatically.

Inputs:
- One or more support case IDs.
- Optional audience override, recipient override, or specific next-action instruction.

Required source-of-truth flow:
1. Use the /connecting skill/protocol for all DFM, OneSupport, Dynamics, or Dataverse access. Reuse the established DFM connection and approved DFM account flow.
2. Open/deep-read each case in DFM, including title, severity, status/reason, owner, latest notes, latest emails, and relevant timeline items.
3. Deep-read the latest appropriate email thread(s) and any relevant Teams context needed to determine the true blocker and next action. Do not rely only on status/reason metadata.
4. Identify the correct ping target:
   - If Microsoft is waiting on the customer, identify the main customer/contact from the case email thread and use that person only when a customer Teams chat is appropriate and available.
   - If the blocker is internal but support-owned, identify the specific engineer, TA, CSAM/CX contact, CSA, or other stakeholder who owns the next action.
   - If the blocker is PG/IcM/bug/Standpoint/pending fix/pending ETA, run /pg-owner-finder logic first. The primary recipient should be the confirmed PG owner, active PG contact, IcM owner/action owner, Standpoint owner, or owning PG team/channel. Do not ping the support engineer by default when they are also trying to find the PG contact or waiting for PG.
   - If no reliable PG owner is found, mark the case as Unresolved owner and show sources checked plus the next source/escalation path; do not stage a generic ping to the support engineer as a substitute.
   - Do not invent recipients. If multiple possible people fit, surface the ambiguity and ask the user before staging.
5. Generate a concise but detailed Teams message that includes the case ID, case title, and exact next actions needed to move the case forward. Preserve clear paragraph spacing.
6. Stage the message in Microsoft Teams with the text waiting in the compose box only. The user must manually review/edit/send. Do not press Enter, Ctrl+Enter, Send, or call any send-message API.

Message requirements:
- Include the case ID and case title near the top.
- Clearly state what is needed from the recipient and by when if the case context supports a date or urgency.
- Make the request specific and actionable, not generic.
- Customer-facing pings must be warm, natural, and safe: no internal-only details, no Scout/automation references, no DFM/internal status jargon unless already customer-visible and appropriate.
- Internal PG pings should include the exact missing item: ETA, owner confirmation, status, blocker, release vehicle, fix validation, customer-safe update, or required data.
- Internal pings should avoid unnecessary private customer data beyond what is needed.

Safety:
- Never send Teams messages automatically.
- Before staging any outbound content visible to another person, show the user the recipient and exact text and wait for explicit confirmation unless the user has explicitly asked for draft-only staging and the final action remains manual in the Teams compose box.
- If the Teams chat cannot be found or opened, report the recipient and draft text instead of sending or guessing another destination.
- If no reliable recipient or next action can be determined, mark that case as blocked with the missing information.

Output:
- For each case, report selected recipient, owner classification, reason they are the right person, evidence source, and whether the Teams draft was staged or blocked.
- Keep a concise queue/status table for multi-case runs.
