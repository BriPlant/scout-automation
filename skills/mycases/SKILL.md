---
name: "mycases"
description: "Deep-dive Brittany's assigned support cases using DFM as source of truth, generate Bricases dashboard, draft close-driving next-action templates, and prepare DFM-tracked replies for confirmation. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill when the user provides Brittany's case IDs and asks for MyCases, Bricases, a deep dive, accurate status, blockers, close-driving actions, next-action templates, editable dashboard emails, approved send packets, or tracked case follow-ups.

Source of truth and access:
- DFM / OneSupport is mandatory primary source of truth for every case. Use Outlook, Teams, IcM, PG threads, Wikis/TSGs, prior dashboards, and WorkIQ only as backup/context.
- Before DFM access, load and follow the `connecting` skill. Use Edge/DFM signed in as brplant@techsupport.microsoft.com.
- Important profile mapping learned from the working flow: the Edge profile display name `DFM-Support` may map to profile directory `Profile 3`, while a directory named `DFM-Support` may show as `Profile 2` and can trigger wrong-tenant/Walbridge auth errors. Prefer the profile whose Edge profile info shows `user_name: brplant@techsupport.microsoft.com`, not just the directory name.
- Use OneSupport/DFM URLs rooted at `https://onesupport.crm.dynamics.com/` for the working DFM case links. Avoid `dfm.crm.dynamics.com` if it redirects to a blocked external/Walbridge tenant.
- If browser automation/CDP cannot attach to the DFM-support profile, do not clear cache, sign out, delete profiles, or force account switching. Mark live DFM refresh as blocked, use the latest prior DFM snapshot plus Outlook/Teams/WorkIQ backup evidence, and clearly state the data gap on every affected card.
- If browser automation is blocked by the Scout Edge mcp-msedge profile, clear only stale mcp-msedge automation-profile PIDs and retry before falling back.
- If DFM data cannot be accessed, mark the status blocked on DFM access and do not claim 100% accuracy.

Required workflow:
1. Parse all case IDs. If the user later provides a corrected current/open case list, restrict the dashboard to exactly those case IDs and remove stale cases from source data, routes, maps, and update objects.
2. Pull live DFM records for each case when possible: case number, DFM incident GUID/link, title, customer, primary contact, severity, owner/queue, state/status reason, modified date, timeline activities, emails, notes, attachments/file events, IcM/PG references, latest substantive customer/internal messages, latest usable customer/internal email recipients, and latest real DFM/M365 email thread evidence. Exclude automated notifications and generated Completed/Pending Send records.
3. For troubleshooting cases, inspect DFM timeline plus uploaded files/logs/DTM/Nebula references where available. If inaccessible, state the exact blocker; do not pretend logs were reviewed.
4. Use backup sources after DFM only to enrich unresolved gaps. Always search latest Outlook case threads by TrackingID before finalizing the dashboard, because same-day replies may materially change next actions.
5. For each case classify blocker owner: CUSTOMER, ENGINEER, PG/IcM, CSAM/TAM/CX/account team, internal collaboration/routing, MANAGER/TA, or DFM/data-access gap.
6. Apply follow-up cadence rules before choosing the close-driving next action:
   - If Microsoft sent a substantive follow-up and the customer has not responded within 2 days, generate an appropriate follow-up unless anyone on the customer chain explicitly requested that Microsoft wait until a specific future date/time. If a wait-until date exists, surface it and do not draft follow-up before that date.
   - If anyone on the customer chain asked Microsoft a question or requested something in the last 24 hours and Microsoft has not responded after that ask, generate a response or next-step follow-up today. Do not classify the case as current solely because the customer ask is less than 24 hours old.
   - For PG/IcM follow-ups, use /pg-icm-follow-up and/or /icm-dive where relevant, and check DFM, IcM, Standpoint, linked bugs, Teams, and available engineering links for the current ETA, relevant bug URL, next-action owner, and PG owner/contact. If ownership/ETA cannot be found, draft a targeted internal ask to identify the PG owner or ETA rather than inventing one.
7. Determine the close-driving next action. If the case is ready to close, label the dashboard action as closure/archive but do not close it from MY CASES. Actual closure must be performed only by the full `case-close` skill.
8. Generate a detailed, warm, professional next-action template. Customer templates must be case-specific and customer-safe. Internal/PG/account-team actions must be written as targeted internal asks, not customer emails.
9. Build a self-contained HTML dashboard named Bricases.html in the workspace using the Clawpilot theme variables. Include one card per case with: case number and DFM link, title, customer, contact, owner, DFM status, blocker, who is blocking progression, next action, editable next-action email, DFM evidence used, backup evidence if used, uploaded file/log status, links, confidence, and data gaps.
10. Every case card must include editable email fields: To, CC, Subject, and Message. To and CC must be editable inputs, not readonly fields. The generated message must be in a textarea so the user can make small edits directly in the dashboard.
11. Every case card must include an `Approved to send after my edits` checkbox and a Copy draft button. The dashboard header must include `Copy approved send packet`, which copies JSON containing approved case IDs, DFM case IDs, latest DFM email activity IDs when available, recipients, subject, and the user's edited body.
12. Do not put one-click Send buttons in a static HTML dashboard. Static HTML cannot use Scout's authenticated DFM/WorkIQ tool context, opens the user's default browser/account, and cannot reliably reply into DFM chains. Mailto creates new chains and can encode badly depending on the client. Outlook web search is not acceptable because the user uses local Outlook and it does not reliably find the chain.
13. The reliable send workflow is: user reviews/edits dashboard -> marks approved cases -> copies approved send packet -> pastes it back to Scout -> Scout sends exactly the pasted/approved packet unless there is an obvious safety issue. The pasted packet plus explicit instruction such as `send these` counts as confirmation for those exact recipients/subjects/bodies. Prefer existing Outlook/M365 thread reply with supportmail/TrackingID for tracking when available; when thread reply is not available through tools, send a new tracked email with the exact TrackingID subject and supportmail CC. Use DFM UI/browser automation only when proven reliable for that specific case/thread. Do not use DFM Dataverse SendEmail API because it can create Completed/Pending Send records that are not delivered.
14. The subject must include the exact TrackingID#<case id>. Include supportmail@techsupport.microsoft.com in CC for tracking unless it is already a To recipient.
15. After sending an approved packet, report which items sent and explicitly identify any rejected/failed tool call by case ID so the user knows what remains unsent.
16. Verify the dashboard contains every requested case ID and no stale/unrequested case IDs, editable To/CC/Subject/Message fields, textareas, approval checkboxes, Copy approved send packet, Copy draft buttons, OneSupport links, data-gap/upload-log notes, and no misleading one-click send/mailto path.

Case-close boundary:
- MY CASES may recommend closure and draft closure/customer updates, but it must not execute case closure directly.
- Any user request to close/archive/resolve a case after MY CASES must invoke the full `case-close` skill.
- Never close a case unless Symptom, Cause, Resolution, and Root cause classification/SAP are populated and verified nonblank after closure.

Sending / privacy rule:
- If the assistant sends messages directly outside the dashboard, preview exact recipients, exact content, and any private-data warning first, then wait for explicit confirmation unless the user has already pasted an approved send packet and explicitly says to send it.
- Only send customer-facing templates to customer threads. Internal templates go to the appropriate internal thread or remain as internal asks. Closure templates can be sent only after customer confirmation is already visible in DFM or the user explicitly confirms.
- Preserve user edits exactly except for safe HTML newline conversion needed by the send tool.

Quality rules:
- Never invent missing titles, owners, statuses, PG owners, ETAs, customer asks, or technical conclusions.
- DFM has priority over all backup data.
- Avoid generic next steps. Every case must include a concrete action that moves it toward closure.
- If evidence is from backup sources because DFM live refresh is blocked, label it as backup evidence and state the confidence/data gap plainly.
