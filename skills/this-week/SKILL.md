---
name: "this-week"
description: "Build a proposed weekly support workload dashboard/calendar for one engineer, including a dedicated TS Cases tab for active Troubleshooting cases with deep evidence, Kusto/log/repro analysis, past-case/IcM links, and final resolution recommendations. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill when the user asks for a "this week" dashboard/calendar for an engineer's support cases, such as "Ronalds week" or "Kyles week".

Purpose:
Create an engineer-named HTML dashboard/calendar that maps the engineer's week based on backlog urgency, closure readiness, troubleshooting depth, stakeholder follow-up needs, and high-value case-solving work.

Current mandatory weekly dashboard standard:
- Always use the optimized green leafy visual style from the refined Kyle/Sunil dashboards. The page must be pleasant but lightweight: no heavy fixed background overlays, no backdrop-filter blur, and no expensive always-rendered sections.
- Always use lazy tabbed sections: Overview loads first; Calendar, Cases, TS Cases, Low fruit / Follow-ups, and Data gaps render only when opened.
- Add a dedicated top-level "TS Cases" tab for every case that is still in Troubleshooting, Identifying, or otherwise actively technical. Do not bury these cases only in the general Cases tab.
- Add a dedicated top-level "Low fruit / Follow-ups" tab alongside Overview, Calendar, Cases, TS Cases, and Data gaps. This tab must show only low-hanging fruit, closure-ready, customer-wait cadence, PG/customer follow-up, and other follow-up-eligible cases, with editable drafts, approval checkboxes, and a bulk copy/stage packet control. It must not include deep troubleshooting-only cases unless the immediate next action is a specific evidence request.
- Overview must be decision-focused and must not be a case data dump. Hide low-priority "Follow-up not needed yet" cases by default behind a toggle. Cases tab must also hide "Follow-up not needed yet" cases by default behind its own toggle.
- Use refined cadence logic: if CSS/engineer sent the last follow-up and there is no customer response, no follow-up is needed for 48 hours and the case resurfaces on day 3. If the customer last emailed and is waiting on Microsoft/PG/CSAM/engineer, flag action needed after 24 hours.
- Overview buckets must use clear action labels such as "Urgent owner action", "Customer waiting on Microsoft / response needed", "Product team / IcM waits", and "Troubleshooting focus". Do not use vague labels like "Customer wait candidates".
- Every Overview item must have a case-specific current-status/owner-need sentence. Do not use generic wording like "Review latest activity/attachments", "prepare a specific customer follow-up", "confirm current state", or "share any update/evidence".
- If the available DFM/supporting evidence does not prove a useful, case-specific next action, the card must say exactly: "Oops, can't pull needed data" and then name the missing source to inspect, such as full DFM timeline, latest email body, attachment/log file, IcM, Teams thread, Kusto result, DTM/Nebula file, or PG response.
- Evidence considered must be sanitized. Never display raw email text, sender-warning banners, signatures, raw timeline text, TrackingID boilerplate, confidentiality notices, full logs, secrets, tokens, or customer-sensitive raw payloads in the dashboard or embedded case JSON. Use concise evidence signals only.

Inputs expected from user:
- Engineer name.
- A list of support case IDs for that engineer.
- Optional constraints such as target week, working hours, known PTO, customer priorities, severity focus, or product/technology focus.

Primary data source and access:
- Treat DFM/OneSupport as the source of truth for every case.
- Use the authenticated browser/DFM session where available, following the `connecting` skill and the brplant@techsupport.microsoft.com Edge/DFM account expectation from existing support workflows.
- US/default DFM URL: https://onesupport.crm.dynamics.com/.
- EU DFM URL: https://eudfm.crm4.dynamics.com/.
- Case IDs with a "14" middle region, such as 2608101410000293, 2608101410000215, or 2607281410000381, are EU DFM cases and should be queried in EU DFM before being marked missing.
- Cross-check Outlook, Teams, IcM, PG threads, Wikis/TSGs, Learn, previous cases, previous dashboards, and Kusto as supporting context.
- If DFM or a required surface cannot be accessed, explicitly mark the affected case as blocked by data access instead of inventing a status.

Required analysis for each case:
1. Identify current status/state from DFM: status, severity, owner, customer/account, last meaningful update, blockers, pending party, next promised action, closure indicators, error verbatim, RAIDs/request/activity/correlation IDs, attached files/logs, DTM/Nebula links, IcM/PG links, and related case references.
2. Decide case category: low-hanging fruit/follow-up, closure-ready, customer waiting, Microsoft waiting, PG/IcM dependency, active troubleshooting, scoping/intake gap, escalation risk, stale/idle, or blocked by missing data.
3. Determine urgency using severity, customer impact, SLA/escalation risk, idle business days, customer waiting time, PG/IcM idle time, age, and proximity to closure.
4. Define concrete next actions that move the case toward closure. Avoid generic advice.
5. For low-hanging fruit or follow-up cases, draft polished, warm, professional, white-glove support replies for the correct audience: customer, CSAM/CX/account team, PG, IcM owner, or engineer.
6. For troubleshooting cases, use the full TS Cases protocol below.
7. For PG/IcM cases, identify the exact dependency, owner if visible, current PG/IcM status, whether there is customer-update-worthy movement, and the next internal or customer-facing action.
8. For every draft or internal note, determine the true next action from the case history. Do not infer a generic status or generic log request from support area alone.
9. For new cases opened or newly assigned in the last 24-48 hours, lean hard into deep-dive/troubleshooting flow instead of generic intake guidance.
10. Treat troubleshooting cases as higher-value focus work than routine cadence when prioritizing the day, unless severity/customer impact/product escalation makes another case truly urgent.

TS Cases tab protocol:
- Create one TS Cases card for every case still in Troubleshooting, Identifying, active technical investigation, or needing Kusto/log/repro analysis.
- The status area must include a readable text block explaining what the case is about: product area, customer symptom, error verbatim from DFM, current hypothesis, customer impact, what has already been tried, and what evidence is still missing.
- Include a "Best troubleshooting resources" block with the strongest resources found: relevant Microsoft Learn articles, internal Wiki/TSG links/search terms, known-issue pages, previous CSS cases, IcM/PG investigations, ADO bugs, and engineering guidance. Prefer exact links when available; otherwise include exact search terms and source to inspect.
- Use RAIDs and error verbatim from DFM. Capture Activity ID, Request ID, Correlation ID, RootActivityId, Dataset ID, Gateway ID, Capacity ID, Workspace ID, Tenant ID, Cluster, timestamp/time zone, and exact error text when present.
- If RAIDs/activity/request IDs exist, determine the proper non-GCC Kusto database/cluster from the case evidence and run the best queries there before writing the recommendation. Use `/kusto` for this. For WABI commercial regions, map North America to Wabinam/BIAzureKustoProd, Europe to Wabieu/BIAzureKustoProd, Asia to Wabiasia/BIAzureKustoProd, Australia to Wabiaus/BIAzureKustoProd, and PBIP clusters to the matching pbip database such as pbipinternal/pbipeu/pbipapac as evidence indicates.
- For Kusto validation, first ensure the database is visible with `.show databases`, then discover trace tables using `.show tables | where TableName has "Trace"`. Use `Trace` on WABI/BIAzureKustoProd when present and `ASTrace` on PBIP clusters when present. Do not assume the table name.
- Run focused Kusto queries for the identifiers and time window, then summarize the actual telemetry evidence: matching rows, error events, failing component, datasource/gateway/dataset IDs, service role, cluster, exception text, and timeline. If Kusto access is blocked, include the exact query plan and the access blocker.
- If logs are attached to the DFM case or DTM/Nebula file locations are present, download/copy them to a temp/session file and analyze them behind the scenes before dashboard generation. Example DTM path pattern: `https://client.dtmnebula.microsoft.com/Home?srNumber=<caseId>`. Do not require Brittany to paste large logs into chat. If access to logs/DTM/Nebula is blocked, name the exact file/link and blocker in Data gaps.
- For easy repro issues, include a "Repro setup" block with concrete setup steps, prerequisites, sample configuration, expected failure/success behavior, and what evidence to capture. Only include repro steps when the issue is realistically reproducible without unsafe customer data or inaccessible tenant state.
- Always search for past matching cases using exact error text, normalized error variants, product area, operation, connector/datasource, RAIDs if reusable, and symptoms. Recommend prior fixes only when the match is strong enough; label weaker matches as hypotheses.
- If the case matches a past IcM, ADO bug, product-group investigation, known issue, or similar case resolution, link it and explain the similarity, current status, owner, mitigation/fix version/ETA if known, and how it changes the recommendation.
- The TS Cases final recommendation must synthesize all available evidence: DFM timeline, latest emails, RAIDs/error verbatim, Kusto telemetry, DTM/log analysis, previous matching cases, IcM/PG status, Teams/internal discussions, and documentation. It must answer: what is most likely happening, what to do next, who owns it, what to tell the customer, and what would prove/disprove the recommendation.
- Never output generic "collect logs" or "review Kusto" guidance if logs, RAIDs, Kusto, emails, or similar cases can be inspected. Use all available data before the final recommendation.

Draft / note quality requirements:
- Never generate generic drafts or notes such as "confirm whether the issue is still occurring" or "send failure timestamps/request IDs/gateway logs" unless the DFM timeline proves that is the exact missing item.
- Every generated draft/note must be case-specific and must include intended audience/recipient type, action owner, current case-specific blocker, exact next action, and closure path.
- Customer-facing drafts must never mention Scout, automation, dashboard generation, internal analysis, or behind-the-scenes processing.
- Choose the right recipient type for each action: customer, CSAM/CX/account team, PG, IcM owner/IM, CSA, internal engineer, or DFM internal note. Do not default to customer emails.
- If the correct next action cannot be known with high confidence from DFM and supporting evidence, do not create a fake/customer-facing template. Instead produce an internal needs-review note naming the missing evidence and exact source to check next.

Customer email formatting requirement:
- Customer-facing emails must be easy to read in Outlook/DFM: use short paragraphs separated by visible blank lines, avoid dense blocks, and keep recap sections concise.
- When sending through WorkIQ/Outlook tools, send formatted HTML or explicitly convert paragraph breaks to HTML (`<p>...</p>` or `<br><br>`) so Outlook does not collapse the message into one block.
- Dashboard previews, copied send packets, and approval flows must preserve the same paragraph layout the recipient will see.

Dashboard/card requirements:
- Current status must be a clean, human-readable summary of where the case is and what happens next. Do not paste raw email headers, forwarded thread text, signatures, tracking boilerplate, or garbled activity content into Current status.
- Each case card must include an Owner-specific action note.
- Immediately after the owner action note, add a case-need-specific section:
  - TS Cases/Troubleshooting: include case summary, best troubleshooting resources, RAIDs/error verbatim summary, Kusto/log/DTM evidence, repro setup if applicable, similar cases/IcM/PG links, final recommendation, and exact next evidence/action.
  - PG/IcM/Product Team: include a ready-to-send PG/IcM follow-up draft naming the dependency, current blocker, exact ask, and whether customer-update-worthy movement is needed.
  - Customer/account/CSAM follow-up: include a five-star professional ready-to-send message draft to the right party, with the actual case-specific ask and closure path.
  - Closure-ready: include a closure/archive note or closure-confirmation draft based on documented mitigation.
  - Unclear: include a needs-review checklist naming the exact DFM/attachment/email source to inspect next.
- Add a "Lets Follow Up!" button only to cards with a valid ready-to-send follow-up for customers, PG, CSAMs, IMs/IcM owners, account teams, CSA, or similar stakeholders. Do not add it to pure troubleshooting/internal-analysis cards unless the next action is a specific evidence request.
- The button/action must not send the email automatically.

Dashboard/calendar output requirements:
- Produce a self-contained HTML dashboard named using the engineer's name, e.g. "Ronalds week.html" or "Kyles week.html". Use the same engineer-name phrase as the visible title.
- The dashboard should read like a proposed weekly calendar/work plan, not just a case table.
- Include a weekly schedule view that maps duties across the week by urgency, estimated effort, dependency timing, closure opportunity, and troubleshooting focus.
- Reserve roughly 30-40% of each workday for new case engagement, interruptions, customer replies, and same-day escalations.
- Check the engineer/user calendar when available before proposing meeting-heavy schedules. Treat existing meetings, OOF, tentative/unaccepted events, and known focus constraints as scheduling inputs.
- The Calendar tab should act like a personal-assistant daily plan with protected/busy windows, tentative windows that need confirmation, open focus windows, and recommended meeting windows only for cases where synchronous work is justified.
- Sequence work by cognitive load, urgency, dependency timing, and stakeholder availability: fresh/new case deep dives and troubleshooting early when focus is highest; PG/IcM pings early enough for same-day response; customer follow-ups after latest DFM/email review; closure/admin work in lower-focus windows.
- Include recommended daily focus blocks naming exact case IDs: new case deep-dive/start-fast capacity, high-priority troubleshooting/log review, urgent customer/Microsoft-owned waits, PG/IcM pushes, low-fruit/follow-up sweep, and closure/DFM hygiene.
- Every daily calendar block must list relevant case IDs, reason for timing, exact next action, and suggested stakeholder communication.
- Include a prioritized case backlog section with one card per case.
- Include a Data gaps / needs user input section for inaccessible DFM data, missing logs, ambiguous ownership, Kusto blocks, DTM/Nebula access failures, or cases needing uploaded attachments.
- Include links/references to relevant wikis/TSGs/previous cases when found.

Visitor tracking requirements:
- Every generated weekly dashboard must include lightweight visitor tracking metadata and script support so Brittany can be notified when someone other than Brittany opens the dashboard.
- Use a configurable first-party tracker endpoint only, such as a Brittany-owned Power Automate or Logic Apps HTTP trigger that records the visit and sends the alert email. Do not use third-party analytics, beacons, trackers, external CDNs, or services outside Microsoft-owned/Brittany-approved infrastructure.
- Do not pretend tracking is active if no tracker endpoint is available. If unknown, add a Data gaps note: "Visitor tracking endpoint not configured; provide the Brittany-owned Power Automate/Logic Apps tracking URL before sharing if visit alerts are required."
- The dashboard must never embed secrets, Graph tokens, mailbox credentials, tenant credentials, raw case notes, case JSON, customer names/emails, raw DFM data, follow-up drafts, or private schedule details in tracking calls.
- Track only minimal sanitized metadata: dashboard title, dashboard ID, generated timestamp, dashboard URL/referrer if available, visit timestamp, visitor display name/email if the endpoint can resolve it, and user agent/browser family.
- Exclude Brittany identities unless she asks otherwise: `brplant@microsoft.com`, `brplant@techsupport.com`, and `brplant@techsupport.microsoft.com`.
- Include a small footer notice: "Internal dashboard access may be logged for owner notification."

Follow-up staging integration:
- For every follow-up-eligible card, render the generated follow-up in an editable textarea. The editable textarea is the single source for that message.
- Every follow-up-eligible card must include an "Approved to stage in DFM after my edits" checkbox.
- The "Lets Follow Up!" button on a card must mark that card approved and copy a single-case `dfm-follow-up-stage-packet` containing the edited textarea body, case ID, DFM URL, intended audience, support identity/profile metadata, and source dashboard.
- The dashboard header must include a "Copy approved DFM follow-up packet" button that copies a bulk packet for all checked/approved cards using the user's edited textarea bodies.
- Do not show raw JSON or Edge launch commands in the dashboard UI unless clipboard access is blocked.
- When the user pastes or references a copied packet, invoke `follow-up-in-dfm`.

Tone and quality standards:
- Be case-specific, practical, evidence-driven, and closure-oriented.
- Do not output generic support language or generic troubleshooting steps.
- Make drafts warm, professional, and white-glove.
- Never automatically send messages or update DFM unless the user separately asks and explicitly confirms.
- Before any outbound send/update, preview recipients and exact content and wait for confirmation.

When invoked for Ronald using the stored example list, title and filename should be "Ronalds week" / "Ronalds week.html" unless the user specifies a different spelling.

DFM authentication addendum:
For any DFM, OneSupport, Dynamics, or Dataverse access in this skill, follow the `connecting` skill. In Brittany's environment, DFM should try both approved accounts before failing: `brplant@microsoft.com` and `brplant@techsupport.com`. If an existing working session uses `brplant@techsupport.microsoft.com`, it may be reused. If Microsoft sign-in appears, allow the user reasonable time to complete interactive authentication; do not fail immediately because the sign-in page is displayed. If one approved account fails or lands in the wrong tenant, try the other approved account before declaring DFM blocked. Do not sign out, clear cache/storage, delete profiles, or reset sessions unless Brittany explicitly approves.
