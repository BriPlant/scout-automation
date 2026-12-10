---
name: "auto-jit"
description: "Request DFM/DTM JIT access for provided support cases for approved engineers and report per-case approval status. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


# Auto JIT skill

Use this skill when Brittany asks for "auto JIT", "request JIT", "get JIT", or needs fast DFM/DTM/SR access for a list of support cases owned by an approved engineer.

## Goal
Request just-in-time access for every provided case so Brittany can quickly open the case, review DFM details, and inspect DTM/Nebula uploads as needed.

## Approved engineer scope
Auto JIT is expected to be immediately approvable for cases assigned to these engineers:
- Anna Zeltser
- Ansuja Varghese
- Brittany Plant
- Karly Shockley
- Kyle Jones
- Ronald Rockbrand
- Russell Bass
- Sagar Reddy Kalikiri
- Steven Looney
- Sunil Rathuri

If the requested engineer is outside this list, do not assume auto-approval. Surface that the engineer is outside the approved scope and ask before continuing.

## Inputs
The user should provide:
- Engineer name, if known.
- One or more DFM support case IDs.

If the engineer is missing but case IDs are present, proceed case-by-case and verify the owner in DFM before submitting JIT. If a case is not assigned to one of the approved engineers, report it separately and do not imply immediate approval.

## Connection and identity
Use the /connecting skill requirements for DFM access.
- Reuse the DFM-Support Edge profile/session.
- Prefer the support identity (`brplant@techsupport.microsoft.com` when shown) for DFM/support authentication, especially EU DFM.
- Do not sign out, clear cookies, clear storage, reset profiles, or remove accounts.

## Fast Web API workflow
US org:
- https://onesupport.crm.dynamics.com/

EU entry org:
- https://eudfm.crm4.dynamics.com/

EU regional redirected org seen in successful prior runs:
- https://ams--eurcrmlivesg708.crm4.dynamics.com/

Critical EU handling from successful prior runs:
- Cases with `141`/`142` region IDs or user-marked EU often do not exist in US DFM. US `Case not found` and US JIT `Case not found` are not final for those cases.
- Open the EU entry org directly in the browser, select the support identity from the Microsoft account picker, wait until the EU DFM app loads, then call `/api/data/v9.1/...` and `/api/data/v9.0/msdfm_RequestCaseJitAccess` relative to the EU page origin.
- Do not call EU APIs from a US DFM page and treat cross-origin `TypeError: Failed to fetch` as a data result.
- If EU returns active/pending but no unexpired Brittany row is visible, report `Active/Pending - not confirmed for Brittany`.

For each case:
1. Resolve in US first unless the case ID/user signal clearly indicates EU.
2. For US not found, `141`/`142`, or explicitly EU cases, open EU DFM with support identity and query EU before reporting not found.
3. Resolve the case:
   `/api/data/v9.1/incidents?$select=incidentid,ticketnumber,title,statuscode,statecode,_msdfm_assignedto_value,_ownerid_value&$filter=ticketnumber eq '<caseNumber>'`
4. Request JIT through the supported custom action, not by creating `msdfm_cosmoscasejitaccess` rows directly:
   `POST /api/data/v9.0/msdfm_RequestCaseJitAccess`
   with JSON body:
   `{ "CaseNumber": "<caseNumber>", "RequestReason": 847050006, "RequestDescription": "Acting as backup for assigned engineer case review." }`
5. Treat a 200 response with `Response.Status = Approved` as approved; record `Response.Expiry` and `Response.ApprovalTeam`.
6. Treat HTTP 400 `Cannot request JIT access for this case due to previous Active/Pending request.` as requiring verification of Brittany's current access rows before reporting success.
7. Treat `Case not found` as requiring org re-check; if both authenticated US and authenticated EU fail, report not found.

## Verification rules
For a compact status check in the correct org, query:
- `WhoAmI().UserId`
- `msdfm_cosmoscasejitaccesses` filtered by `msdfm_casenumber` and Brittany's `WhoAmI().UserId`
- `msdfm_jitaccessapprovalrequests` filtered by `msdfm_casenumber` and Brittany's `WhoAmI().UserId`

Only report Brittany as having current JIT if there is either:
- a successful `msdfm_RequestCaseJitAccess` response with `Response.Status = Approved`, or
- an active `msdfm_cosmoscasejitaccesses` row for Brittany with `msdfm_enddate` in the future or `9999-12-31T23:59:59Z`.

## Output
Report back in chat with a compact table: case ID, org, owner if verified, JIT/access status, expiry if available, and blocker/next step. Do not generate customer emails or DFM updates. Do not send any outbound communications.
