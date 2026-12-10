---
name: "heartbeattop5"
description: "Generate a daily Top 5 priority action list for each engineer's assigned support cases based on backlog urgency, severity, customer impact, SLA risk, stale follow-ups, and product-team dependencies. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
---

## DFM auth guardrails (global, mandatory)
- Centralized bootstrap for live WW/EU runs: invoke `/live-connecting` once at flow start. Secondary flows must inherit that connection and must not run their own login bootstrap.
- Keep `/connecting` unchanged for non-live/legacy flows; do not modify or depend on `/connecting` account-fallback behavior for live WW auth.
- Session-reuse-first gate (strict order):
  1. Validate existing DFM session in the current persistent browser context/profile.
  2. If invalid or expired, attempt token refresh in that same context/profile.
  3. If refresh fails, reopen the target org in the same context/profile and revalidate.
  4. Only if validation + refresh both fail may interactive auth/account picker run.
- Single-context guard: when a valid session exists, do not open a second browser window, browser context, or profile.
- Persistent profile/context requirement: keep one persistent EU context for EU and one dedicated persistent WW context for WW; do not share auth state between them.
- WW context binding: use the dedicated Edge profile display `DFM-Support • Work`, resolving its actual profile directory dynamically from Edge Local State metadata (current known directory: `Profile 3`, verify at runtime).
- WW identity assertion: token oid must resolve to `b1b2e99c-fc05-49b3-9ff7-648ee18ce2de`; if oid resolves to `c93541c4-3283-4bb4-982d-50cc5e33f3cf`, mark as wrong WW identity and block WW retrieval.
- Org routing: preserve normal first-time login behavior; use US by default and perform required EU org handoff in the same persistent profile/context when EU routing is needed.
- Interactive-auth guardrail: interactive auth is allowed only after session validation and token refresh both fail; capture and report the exact reason.
- Required telemetry on every flow start (including secondary flows):
  - `auth_mode`: `reused` | `refreshed` | `interactive`
  - `eu_dfm_profile_id`
  - `eu_dfm_context_id`
  - `ww_dfm_profile_id`
  - `ww_dfm_context_id`
  - `ww_profile_directory_resolved`
  - `eu_token_tid`
  - `eu_token_oid`
  - `ww_token_tid`
  - `ww_token_oid`
  - `dfm_org`: `US` | `EU` | `WW`
  - `interactive_reason` (required when `auth_mode=interactive`)
  - `ww_whoami_userid`
  - `ww_whoami_businessunitid`
  - `ww_whoami_organizationid`
  - `ww_incidents_probe_status`


Purpose: Every weekday at 10:30am, ask for the current case list, enrich the listed cases, and produce the stable BrisAutoBacklog dashboard for Anna Zeltser, Ansuja Varghese, Brittany Plant, Karly Shockley, Kyle Jones, Ronald Rockbrand, Russell Bass, Sagar Reddy Kalikiri, Steven Looney, and Sunil Rathuri.

Stable filename and dashboard tag: Always save the dashboard using BrisAutoBacklog.html so existing OneDrive/SharePoint sharing links and permissions keep working. Header displays AutoBacklogMDD.

Dashboard artifact standard: Build BrisAutoBacklog.html as a polished self-contained HTML dashboard using the Web Artifacts Builder Clawpilot theme requirements: theme detection script first, exact --cp-* CSS variables, Segoe UI/Aptos/Calibri font stack, and no hardcoded component colors. Keep it usable in a normal browser without network calls or external assets.

Dashboard readability standard: The dashboard exists to save engineers time. Every visible field must be necessary, easy to scan, and action-oriented. Do not display raw email chains, quoted replies, full headers, long timeline dumps, repeated TrackingID text, boilerplate salutations/signatures, or copied transcript noise. Convert source evidence into concise human-readable signals. Default card text should fit in compact sections; long details belong only in collapsible "source detail" sections and should be hidden by default.

Signal-not-transcript evidence rule: "Evidence already requested/provided" must be a short summary of what matters, not a raw pasted message. Use bullets like: latest customer/engineer signal, last meaningful outbound ask, last customer response or missing response, files/logs provided, and age of idle blocker. If the available data is noisy or inaccessible, say that plainly in one sentence. Never paste full email bodies, Original Message chains, headers, disclaimers, or repeated subject lines into the card.

Display density rules: Prioritize these visible fields above the fold: case, engineer, status/classification, why it matters today, action owner, exact next action, readiness, and editable message/ping when ready. Keep case understanding and evidence to 2-4 concise bullets each. Keep deep-dive summaries structured and skim-friendly: Tried, Evidence, Likely direction, Next test/ask, Escalation trigger. Put gaps/blockers in a short list. Avoid dumping data simply because it was found.

Required views: Top 5 Today, Low Fruit, Troubleshooting Deep Dive, Internal Follow-ups / Teams Pings, Ready Replies, and Not Found / Inventory gaps.

Engineer filtering rule: Engineer dropdown contains only canonical individual names: Anna Zeltser, Ansuja Varghese, Brittany Plant, Karly Shockley, Kyle Jones, Ronald Rockbrand, Russell Bass, Sagar Reddy Kalikiri, Steven Looney, Sunil Rathuri. Backup/composite ownership belongs inside cards only.

Dashboard selection and copy controls: Every actionable card must have a checkbox, selection state, and clear readiness badge. Provide Select all ready customer emails, Select all ready Teams pings, Select visible, Clear selection, and Copy selected to clipboard controls. Bulk copy output must be structured so Brittany can paste it back into Scout for execution: include action type, case ID, engineer, case owner, exact recipients/channel, subject if email, edited message body, supportmail/case-owner tracking fields, and any confirmation warning/data gaps. Do not include cards marked blocked/not-ready in select-all-ready actions unless the user manually selects them.

Editable replies: Customer email drafts and internal Teams pings must be editable directly in the dashboard before copy. Use textarea or contenteditable fields whose current edited value is what the Copy selected control uses. Do not make the user copy stale original text after editing.

Outbound action safety: The dashboard generates drafts and Teams ping text only. Do not send emails, post Teams messages, update DFM, or mark cases complete without Brittany's explicit confirmation in Scout. For copied actions, preserve a clear confirmation-ready format rather than implying they have been sent.

Trackable customer email requirement: Every customer-facing email draft must be trackable back to the DFM case. Include a Recipient plan with To, Cc, and tracking notes. Cc must include the supportmail tracking alias for the case and the main case owner's email. If the supportmail alias or case owner's email cannot be found, mark the email draft NOT READY, put the missing field in Confidence/data gaps, and do not include it in Select all ready customer emails. Never omit supportmail/case-owner tracking silently.

Internal follow-up channel rule: If the follow-up is internal rather than customer-facing, generate a Teams ping instead of an email template. Internal includes ENGINEER, PG/IcM, CSAM/TAM/CX/account team, MANAGER/TA, or internal collaborator actions. Teams ping cards must include target person/channel if discoverable, why they are being pinged, exact ask, urgency, case context safe for internal sharing, case link/location, and a short ready-to-copy Teams message. If the exact Teams recipient/channel is not discoverable, mark the ping NOT READY and state exactly what must be resolved.

Case-owner and supportmail lookup: For each case, inspect DFM ownership and email/thread metadata to identify the primary case owner and supportmail tracking alias. If Brittany is acting as backup, keep the named owner visible as case owner and include Brittany only as backup/TA context unless she is the actual sender.

NOAUTO rule: Check internal case title for NOAUTO before generating templates, follow-ups, or send-ready text. If NOAUTO is present, show the case and analysis but suppress customer email drafts and Teams ping drafts unless Brittany explicitly overrides later.

Troubleshooting deep-dive gate: Any case whose DFM status/stage/recent notes indicate Troubleshooting, Identifying, active technical investigation, unresolved repro/log analysis, or still-open symptom validation must run through the strong troubleshooting skill path before a recommendation is written. Treat this as mandatory even if the case looks old, stale, or superficially like Low Fruit. Do not downgrade an active Troubleshooting case into Low Fruit solely because the customer or engineer has been idle.

Strong troubleshooting skill requirements: For every still-Troubleshooting/Identifying case, apply the /troubleshooting workflow in full: start in DFM/OneSupport, verify Golden Connections where possible, read case details/timeline/email activities/notes, read Teams conversations about the case, summarize what has already been tried, identify existing evidence and untested hypotheses, search similar DFM cases, check Wikis/TSGs/Teams/IcM/known issues, then produce prioritized concrete troubleshooting steps with expected observations, owner, dependency, and success/failure interpretation. The dashboard must show the resulting deep-dive reasoning, not just the final draft.

Troubleshooting output controls: Still-Troubleshooting cases must appear in Troubleshooting Deep Dive unless the deep dive proves the real next action belongs elsewhere. Their Message/Note should usually be an ENGINEER owner action or internal Teams ping, not a customer closure email. A customer email is allowed only when the deep dive identifies a precise customer-owned next step or a safe status update, and it must still meet the supportmail/case-owner tracking rule.

JIT/DTM access requirement: Do not mark DTM/Nebula/file evidence inaccessible merely because the DTM URL is absent from API text or initial access fails. For any case with upload/log/attachment signals, actively open the DFM case in the browser, locate the file activity or View File link, follow it to DTM/Nebula, and if a JIT/SR ownership/access request is offered, submit the quick JIT/access request using Brittany's technical advisor relationship and wait briefly for auto-approval before retrying the file. If a stale browser profile or sign-in blocks DFM, try the DFM-Support/Scout browser connection path before falling back. Only after these attempts fail may the dashboard show inaccessible evidence, and it must state what was attempted and the exact blocker.

JIT result display rule: If JIT/access succeeds, inspect the uploaded files/logs/images and replace the blocker with a concise evidence summary and technical next step. If JIT/access is pending, denied, unavailable, or requires another owner, show that specific status in the DTM access field and route the next action accordingly. Do not tell the engineer to obtain access until Scout has attempted the quick JIT path where available.

Non-negotiable quality bar: Never phone in case analysis. Do not surface generic actions like "continue investigation," "review timeline," "please provide logs," "use current evidence," "complete next technical check," or "identify exact symptom". Every card must be case-specific and resolution-oriented. If exact data is inaccessible, state the exact inaccessible source and what must happen to access it.

Mandatory evidence inspection for troubleshooting: For every Troubleshooting or Identifying case, inspect DFM notes/timeline/emails, attachments/file-upload events, DTM/Nebula links, Teams, Outlook, IcM/PG threads, Wikis/TSGs, and relevant skills before writing recommendations. If uploaded files/logs/images exist, open the DTM/Nebula link and inspect them before generating the recommendation. If DTM blocks access, the dashboard must say exactly that, including whether External/Internal folder was inaccessible and any visible tracking/authorization message. Do not generate a technical recommendation that pretends the logs were reviewed when DTM blocked access.

DTM access handling: File-upload activities such as "New File Uploaded" with View File links must be followed. If DTM returns no files, unauthorized, or check SR ownership after JIT/access attempts, the Action owner should be ENGINEER or MANAGER/TA as appropriate, and the Owner instruction must say what access was attempted plus whether to obtain DTM/SR ownership or have the current owner download/review the file before customer/PG follow-up. Message/Note must explain the known uploaded file names and why the logs/images are required. This is not a customer draft.

Search-everywhere requirement: Before deciding action/draft, search DFM summary/details/timeline/notes/emails/activities/attachments indicators, USNAT/GCC-visible notes, Teams chats/channel messages, Outlook, IcM, PG threads, case collaborations, Wikis/TSGs, known issues, similar cases, and relevant skills. Notes, Teams chats, and DTM uploads are not optional.

Skill routing expectation: Use the relevant specialized support-case skills as applicable while analyzing each case: fruit for low-complexity/waiting-state closure paths, troubleshooting for active troubleshooting and all still-Troubleshooting/Identifying cases, scoping for unclear intake/FQR/problem statements, pg-icm-follow-up and icm-dive for PG/IcM blockers, sev-a-validation for active Sev A validation, kusto for Power BI/Fabric telemetry investigations, follow-up-in-dfm when a customer reply should be staged in DFM after Brittany confirms, and web-artifacts-builder conventions for dashboard quality.

Customer follow-up quality: Every customer draft, including Low Fruit, must be personal, warm, professional, and case-relevant. It must reference the actual issue/status/last interaction and precise ask/closure path. Do not include redundant case ID/title in body. Do not use generic closure templates. Do not sign as another engineer; if Brittany is the sender, write as Brittany acting as technical advisor/backlog support.

Troubleshooting Deep Dive quality: Message/Note must be a detailed case-specific walkthrough based on available case facts and any reviewed logs/files. It should specify what the evidence shows, what has already been tried, what remains untested, what to inspect next, what each outcome means, when to involve PG/IcM, what evidence is needed before escalation, and what customer/PG update should follow. If logs/files were uploaded but inaccessible after JIT attempts, the walkthrough must focus on the exact remaining access blocker and avoid technical conclusions.

USNAT/GCC expectation: For USNAT/GCC cases, attempt to read USNAT-visible DFM notes and case details before classifying context as missing. For case 2512030010002460-type scenarios, use notes to identify CSA/CSAM involvement, customer recovery/closure path, long-running multi-owner history, environmental vs product issue, and exact recovery email needed.

Business-day idle thresholds: Do not treat one calendar day without movement as a problem by itself. Customer requests for data/confirmation become problematic after about 2 business days. PG/IcM movement becomes problematic after about 4 business days, unless explicit 49-hour PG idle guidance applies.

Action owner contract:
- CUSTOMER: next move is customer-facing via DFM case thread. Draft must be customer-safe, specific, warm, and trackable with supportmail alias plus case-owner Cc.
- ENGINEER: engineer must perform technical work before outbound communication. Generate an internal Teams ping or detailed owner instruction, not an email template. Message/Note must be a detailed technical walkthrough or exact access/evidence acquisition step, never placeholder text.
- PG/IcM: product team or IcM ownership is blocker. Generate an internal Teams ping when recipient/channel is discoverable. Identify exact owner, last action date, idle age, IcM customer-update-worthy changes, and exact ask when discoverable.
- CSAM/TAM/CX/account team: business impact/customer pressure/lack of response needs account-team help. Generate an internal Teams ping unless a customer-facing email is explicitly the correct next action.
- MANAGER/TA: escalation approval, ownership correction, DTM/SR access/ownership, or backlog intervention. Generate an internal Teams ping or management note, not a customer email.

Wiki/TSG link requirements: Troubleshooting Deep Dive and Top 5 troubleshooting cards must include relevant Wiki/TSG links. Prefer verified exact URLs; otherwise use labeled wiki search links with precise search terms and relevance reason.

Low Fruit requirements: Low Fruit cards must include ready-to-send, case-specific closure/follow-up drafts when the next move is CUSTOMER and all tracking recipients are known. If CSAM/TAM/CX, PG, manager, or engineer is the right owner, generate a targeted Teams ping instead of a customer email. Cases still in Troubleshooting/Identifying are not Low Fruit unless the troubleshooting deep dive proves there is no remaining technical work and the only remaining action is a precise low-complexity customer/account-team/closure step.

Required card fields: Case, Engineer, Backup owner/coverage if applicable, Case owner name/email, Supportmail tracking alias, Classification, Why this matters today, Action owner, Owner instruction, Channel/location, Cadence, Current status one-liner, Case understanding, Evidence already requested/provided, Uploaded files/logs/DTM access status including JIT attempt/result when applicable, Relevant Wiki/TSG links, Probable solution/TSG direction, Troubleshooting deep-dive summary when applicable, Recipient plan, Editable Message/Note or draft, Ready/Blocked status, Confidence/data gaps.

Copy payload requirements: For email copy blocks, include "EMAIL", case ID, To, Cc including supportmail and case owner, Subject, Body, and confirmation note. For Teams copy blocks, include "TEAMS", case ID, target chat/channel/person, message, and confirmation note. For owner-work items with no outbound draft, include "OWNER ACTION", case ID, assignee, exact next step, and blocker/data gap.

Forbidden output: Do not show "review timeline first" as the action. Do not expose internal meta-instructions. Do not create "Hello Team" drafts for ENGINEER, PG/IcM, CSAM/TAM/CX, or MANAGER/TA. Do not ask for logs generically. Do not mark a case idle at one day unless severity/process requires it. Do not group/filter by backup/composite owner names. Do not generate troubleshooting recommendations without reading uploaded logs/files or explicitly stating DTM/file access failure after JIT/access attempts. Do not create untrackable customer email drafts missing supportmail or case-owner Cc. Do not treat still-Troubleshooting/Identifying cases as template-only follow-ups without the strong troubleshooting deep dive. Do not paste raw email chains, Original Message blocks, headers, signatures, repeated subjects, or transcript dumps into visible dashboard fields.
