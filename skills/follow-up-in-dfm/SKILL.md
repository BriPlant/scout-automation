---
name: "follow-up-in-dfm"
description: "Open a DFM case, reply-all to the latest email, and stage a generated follow-up message in the DFM email chain for engineer review. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill when the user asks to stage a generated follow-up in DFM, or when a dashboard action such as "Lets Follow Up!" queues/copies a follow-up request for a case.

Purpose:
Open the target DFM/OneSupport case using the current user's dedicated DFM-Support Microsoft Edge profile/session, find the latest appropriate email in the case, click Reply All, paste the generated follow-up message into the DFM email editor, close/avoid the slow Copilot auto-draft/email-assist pane when it appears, and stop with the reply draft staged for the assigned engineer to review and send manually.

Inputs expected:
- Case ID, usually from a dashboard button or user message.
- Optional DFM URL and generated follow-up body. If not supplied, retrieve the matching case and follow-up body from the latest relevant dashboard HTML, such as Kyles week.html.
- Intended audience type: customer, PG/Product Group, CSAM/CX/account team, IM/IcM owner, CSA, or other stakeholder.
- Engineer/owner name when available.
- Optional test-recipient override packet fields, e.g. `testMode: true`, `recipientOverride`, and `noCustomerRecipients: true`.

Current-user DFM profile rule:
- Always use the current user's DFM-Support Edge profile signed in as `ALIAS@techsupport.microsoft.com`.
- Never use the work/corporate profile signed in as `ALIAS@microsoft.com`.
- In this environment, the user is `brplant`, the DFM identity is `brplant@techsupport.microsoft.com`, and the DFM-Support Edge profile directory is `Profile 3`.
- For other users, discover the profile directory from Edge Local State by finding the profile named `DFM-Support` or the profile whose `user_name` ends with `@techsupport.microsoft.com`; do not assume `Profile 3` unless the payload or local profile cache confirms it.

Primary access rules:
- Never rely on a static dashboard or default browser link to perform DFM automation. Static HTML can queue/copy a request only; Scout performs the authenticated DFM automation.
- Prefer the Scout-controlled browser session if it is already authenticated to DFM with the support identity, because Scout can click Reply All and paste the body there.
- If launching Edge externally is needed, open DFM links with an explicit Edge launch using the discovered DFM-Support profile directory, e.g. `Start-Process msedge.exe -ArgumentList '--profile-directory="Profile 3"', '<DFM URL>'`. Do not use default browser/profile behavior.
- Reuse the existing DFM/OneSupport session in that profile; do not sign out, clear cache/storage, reset profiles, or switch accounts.
- US/default DFM: https://onesupport.crm.dynamics.com/.
- EU DFM: https://eudfm.crm4.dynamics.com/ for EU cases, including IDs with the "14" middle region pattern.

Execution steps:
1. Validate or retrieve the case ID, DFM URL, audience, and message body. If the user only gives a case ID from a dashboard, parse the dashboard's CASES data for `followUpMessage`.
2. Discover or confirm the current user's DFM-Support profile directory and support identity (`ALIAS@techsupport.microsoft.com`).
3. Open the DFM case in an automatable DFM browser session using the support identity. Confirm the visible case ID matches the requested case.
4. Close obstructive side panes or flyouts before interacting with email, especially Copilot, Copilot workload, Email Assist, Write an email, or generated auto-draft panes. Prefer close/collapse buttons or Escape; never wait for the Copilot auto-draft content if the close/collapse control is available.
5. Open the Timeline tab/section and look for the latest appropriate email activity for the intended audience. If timeline filtering hides emails, query DFM Web API activity pointers/emails to identify whether a tracked email exists, then open the email record directly if possible.
6. If a suitable email exists, use the email activity's command/ribbon action to choose Reply All. Do not create a standalone new email unless the user explicitly approves that fallback.
7. Wait for the DFM email editor. If Copilot email drafting/assist loads inside the email form, close or collapse that pane immediately before it finishes loading when possible.
8. If the packet has `testMode: true`, `noCustomerRecipients: true`, or `recipientOverride`, remove all original Reply All recipients before staging and set recipients exactly from `recipientOverride.to`, `recipientOverride.cc`, and `recipientOverride.bcc`. For the current test flow, only `brplant@techsupport.microsoft.com` and `kylejones@microsoft.com` should receive staged emails. Do not leave any customer/external recipients.
9. Paste the generated follow-up body exactly, preserving paragraph breaks. Do not click Send.
10. Stop with the DFM reply draft open for engineer review, and report the case ID, intended audience, and final staged recipients.

Safety and review requirements:
- Never send the email. The final state must be a DFM reply draft populated for engineer review.
- If any button or dashboard says "follow up," interpret it as stage-only unless the user separately asks to send and explicitly confirms.
- Do not invent recipients. Normal mode uses Reply All recipients from the case thread. Test/override mode may replace recipients only when explicitly specified in the packet/user instruction.
- If no suitable latest email exists, stop and report that DFM has no reply-all email activity for that case; do not silently fall back to standalone new email.
- For customer-facing drafts, never mention Scout, automation, dashboard generation, internal analysis, "not inspected in Scout," or other behind-the-scenes processing.
- Do not refer to the recipient as "customer" in the message body. Use the contact name, team name, or natural wording such as "your team" only when appropriate.
- Keep customer-facing wording warm, personable, detailed, and case-specific. Avoid mechanical labels such as "current blocker," "exact next action," "closure path," "what we will use," or "based on the latest status we have documented."

Eligibility:
- This skill is for cases needing follow-up to customers, PG, CSAMs, IMs/IcM owners, account teams, CSA, or similar stakeholders.
- Do not use it for pure troubleshooting/internal-analysis cases.
- Exception: use it for troubleshooting cases only when the case-specific next step is to request missing logs, traces, screenshots, repro details, or other evidence from the customer or stakeholder.

Failure handling:
- If DFM opens in `ALIAS@microsoft.com` or the work profile, stop, close only that tab/window if safe, and relaunch with the DFM-Support profile directory; do not sign out or clear storage.
- If DFM cannot be accessed, mark the action blocked by DFM access and do not attempt alternate accounts.
- If no suitable latest email exists, report which part is missing and ask whether to create a new DFM-tracked email instead.
- If the generated message includes Scout/internal-processing wording or generic/mechanical dashboard labels, stop and rewrite it safely before staging.
