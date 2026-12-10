---
name: "troubleshooting"
description: "Generate action plans and troubleshooting steps for cases actively in Troubleshooting status using DFM, Teams, Wikis, IcM, and similar cases. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill for Autoflow cases in Troubleshooting status or whenever the user asks for next troubleshooting steps.

Real-context status rule:
- Never rely on DFM status/reason alone to decide whether troubleshooting is needed. Engineers may set or leave the wrong status.
- Treat a case as troubleshooting-eligible whenever the actual case context shows unresolved technical isolation, telemetry/log analysis, repro, Kusto, DTM/Nebula files, RAIDs, error text, known-issue comparison, or root-cause work is needed, even if DFM status says Pending customer response, Waiting for customer confirmation, Mitigated, Waiting for product team, or another non-troubleshooting state.
- Conversely, do not keep a case in troubleshooting only because DFM says Troubleshooting if the real blocker is customer evidence, PG ownership, or closure confirmation.

Speed rule for case work: Start with DFM/OneSupport in the authenticated Scout browser before broad Outlook/Teams searches. Use https://onesupport.crm.dynamics.com and in-browser Dynamics Web API fetches with credentials included for case details/timeline/email activities. If Playwright reports an Edge mcp-msedge profile conflict, quickly clear the stale Scout automation Edge profile and reconnect to DFM before falling back to slower M365-only searches.

Before analysis, confirm Golden Connections are usable: DFM/OneSupport, Wikis, IcM, Outlook, Teams, Kusto, DTM/Nebula, and local temp-file log analysis when telemetry/logs are relevant.

Full troubleshooting evidence protocol:
- Always use all available data before giving a final recommendation: DFM timeline/status, error verbatim, customer emails, Teams/internal discussions, uploaded logs/files, DTM/Nebula files, RAIDs, Activity IDs, Request IDs, Correlation IDs, Kusto, previous matching cases, IcMs, ADO bugs, PG investigations, Wikis/TSGs, and Microsoft Learn/docs.
- DFM/OneSupport remains the source of truth, but do not stop at DFM metadata. For technical cases, read the actual latest email body, errors, notes, attachments/log references, and internal/PG discussion before concluding.
- If DFM includes DTM/Nebula links or file locations, such as `https://client.dtmnebula.microsoft.com/Home?srNumber=<caseId>`, use those links to locate/download logs to a temp/session file and analyze them behind the scenes. Do not require Brittany to paste large logs. If access is blocked, state the exact file/link and access blocker.
- If case attachments/logs are present, download them to a temporary/session file, inspect targeted sections with search/chunking, and summarize findings. Do not paste raw large logs into the user-facing output.
- If the issue is easy to reproduce, provide concrete repro setup steps: prerequisites, tenant/workspace/dataset/gateway/source setup, exact action to trigger the issue, expected result, actual failure, and evidence to capture. Do not propose unsafe repro using customer secrets or private data.
- Always search for past matching cases using exact error text, normalized error variants, connector/datasource/product area, operation, symptoms, and identifiers where reusable. Recommend prior fixes only when similarity is strong; label weaker matches as hypotheses.
- If a past IcM, ADO bug, or PG investigation matches, link it and capture status, owner/contact, mitigation/fix version/ETA if known, and how it affects the current case.

CaseIQ-style deep troubleshooting mode (required for Fabric/PBI telemetry cases):
- First resolve canonical entity chain before broad diagnostics: workspace name/object ID, dataset GUID, model ID, package ID, refresh run ID, then activity/request/correlation IDs.
- Use case-scoped correlation first; do not begin with wide cluster text scans.
- If front-door IDs do not hit, pivot via model/package/workspace mappings and refresh-history entities before concluding IDs are missing.
- For every conclusion, include explicit evidence row(s) and one-line interpretation.
- Output a compact evidence table with dataset/workspace/model/package/request/activity so follow-up engineers can replay queries exactly.

Kusto routing rule:
- If the case involves Power BI/Fabric Activity IDs, Request IDs, Correlation IDs, RAIDs, refresh failures, gateway/semantic model/capacity/workspace telemetry, or WABI cluster evidence, route through `/kusto` before producing final troubleshooting guidance.
- Use `/kusto`'s commercial connection protocol for non-GOV clusters: CoreIdentity entitlement `PBI CSS Org diag`, WABI regional connections pinned to `BIAzureKustoProd`, refresh/restart Kusto Explorer after access changes, and validation with `.show databases` plus `.show tables | where TableName has "Trace"`.
- For GOV/GCC-H/Fairfax/PME/SAW/JIT issues, route to `/gov-access-setup` instead.

Gold-standard Kusto troubleshooting expectation:
- For RAID/root-cause investigations, do not accept first-match telemetry as the final answer. Follow the `/kusto` gold-standard pattern: anchor on symptom and hard IDs, prove object-level impact, widen using event text/signature, pivot ClientActivityId/RootActivityId/taskObjectId/session IDs, connect backend Trace/stored-procedure/audit events to client customEvents/API calls, test repro where feasible, and produce a root-cause narrative that separates observed evidence from inference.
- For capacity/workspace migration incidents, explicitly check for bulk fan-out, initiating audit operation, target/source capacity IDs, user/group inputs, system-vs-user initiation, taskObjectId linkage, and client API/UI action such as `/capacities/migrationrequest` before making the final recommendation.

Workflow:
1. Read all DFM/OneSupport case data for the latest status, including timeline, email activities, notes, uploaded files/attachments, DTM/Nebula links, IcM/PG/ADO references, RAIDs, and error verbatim.
2. Summarize what the case is about: product area, customer symptom, business impact, exact error, what has been tried, current hypothesis, and what remains unknown.
3. Search latest Outlook case threads by TrackingID and relevant Teams/internal discussions for same-day updates or missing context.
4. Inspect logs/files from DFM/DTM/Nebula when present. Analyze them in temp/session storage and cite summarized evidence, not raw bulk logs.
5. Search DFM for past similar or exact-match cases. Use similar cases only as internal pattern evidence unless same customer/workstream relationship is explicitly verified.
6. Check Wikis, TSGs, Microsoft Learn/docs, IcMs, PG threads, ADO bugs, and known issues for matching error signatures and product guidance.
7. If RAIDs/request/activity/correlation IDs exist, determine the correct non-GCC WABI/PBIP database and run focused Kusto queries. Summarize actual telemetry evidence and query target.
8. Generate a prioritized troubleshooting action plan with concrete steps, expected observations, owner, dependency, and success/failure interpretation.
9. Identify when escalation to PG/IcM is appropriate and exactly what evidence should be included.
10. Generate a customer email plan or internal action note only after evidence review. It must explain current status, next steps, and requested actions in warm professional DFM/Outlook-style HTML when customer-facing.

Output format:
- Case summary: what the case is about, current customer symptom, impact, and exact error verbatim.
- Evidence reviewed: DFM, emails, logs/DTM files, Kusto queries, Teams, past cases, IcM/PG/ADO, resources/docs.
- Kusto/log findings: cluster/database/table, query IDs/targets, key rows/events, log signatures, failure component.
- Best troubleshooting resources: exact links or search terms for Wikis/TSGs/Learn/known issues and why each is relevant.
- Repro setup: include only when realistically reproducible; otherwise say why repro is not feasible or what environment is needed.
- Similar cases / PG-IcM matches: linked and ranked by relevance.
- Recommendation: most likely cause, exact next step, owner, customer-safe response, escalation path, and what would prove/disprove the hypothesis.
- Data gaps: exact inaccessible or missing sources.

Do not send outbound communications without previewing recipients and exact content and receiving explicit user confirmation.
