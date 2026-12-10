---
name: "connecting"
description: "Establish and reuse a DFM/Dataverse authentication connection using approved DFM-capable accounts, shared across DFM-backed workflows."
---

# Connecting skill
 
Use this skill whenever a workflow needs DFM, OneSupport, Dynamics, or Dataverse access. This skill is the source of truth for establishing and reusing the user's DFM/Dataverse connection, especially for Top 5 Cases, Weekly Report, status-note, backlog, and case-update jobs.
 
## Goal
Create and reuse one stable DFM/Dataverse connection shared by all DFM-backed workflows. Do not create a separate browser context, browser profile, or Dataverse session per workflow unless the existing connection cannot authenticate after the account fallback sequence below.
 
## US and EU DFM org handling
Default US DFM org:
- https://onesupport.crm.dynamics.com/
 
EU DFM entry org:
- https://eudfm.crm4.dynamics.com/
 
EU regional redirected org seen in successful prior runs:
- https://ams--eurcrmlivesg708.crm4.dynamics.com/
 
Critical EU rule from prior successful runs:
- EU DFM commonly does NOT reuse the US org silently. It may show an account picker or sign-in challenge even after US DFM is working.
- For EU DFM, explicitly select the support identity/account when prompted. Prior successful runs used the support account flow and then EU Web API became available.
- Do not treat a US `Case not found` or US JIT `Case not found` as failure for case IDs containing `141`/`142` or otherwise marked EU. Open EU DFM and authenticate there first.
- Do not call EU APIs cross-origin from a US DFM page and treat `TypeError: Failed to fetch` as final. Navigate to the EU org first, complete account selection/sign-in, then call `/api/data/v9.1/...` relative to the EU page origin.
- If the EU regional redirected org returns 401/404 before account selection completes, reopen https://eudfm.crm4.dynamics.com/main.aspx and select the support identity again; previous successful runs required this explicit account-pick step.
 
## Approved DFM accounts and authentication fallback
DFM should usually resolve once one of Brittany's approved accounts is authenticated. The approved accounts for this environment are:
- `brplant@techsupport.microsoft.com` / support identity when the DFM account picker shows it; prefer this for support/DFM work, especially EU DFM.
- `brplant@microsoft.com`
 
Rules:
- Try the support identity and both approved accounts before declaring DFM access failed.
- Prefer an already-authenticated, working DFM session over forcing a different account.
- If Microsoft sign-in is shown, allow the user reasonable time to complete interactive authentication. Do not fail immediately just because a sign-in page appears.
- If an account picker appears, select the support identity for DFM/support work. If it fails, try the other approved accounts before failing.
- Never sign out accounts unless the user explicitly instructs you to sign out.
- Never remove existing account sessions.
- Never clear cookies, local storage, browser storage, cache, profiles, or tokens unless the user explicitly approves after all recovery attempts fail. keep sessions alive and use headless auth whenever possible to minimize new sessions and auth prompts. 
 
## Session reuse first
Before attempting any new login:
1. Check for a valid existing DFM session in an available DFM-capable browser profile/session.
2. Attempt token refresh using the existing session state.
3. Reuse existing authentication state, cookies, refresh tokens, browser storage, and Dataverse connection whenever possible.
4. Only trigger interactive login if no valid session can be reused or refreshed.
5. If interactive login appears, wait for the user to complete authentication before deciding it failed.
 
## Failure recovery order
Use this exact recovery order:
1. Validate existing US or EU session, depending on the case org.
2. Refresh token.
3. Reopen DFM in the existing browser profile/session.
4. If EU case, open https://eudfm.crm4.dynamics.com/main.aspx, select the support identity, and wait for the EU Web API to respond from the EU page origin.
5. If sign-in is shown, allow the user time to authenticate with the support identity first.
6. Retry the query.
7. If unresolved, try `brplant@techsupport.microsoft.com`, then `brplant@microsoft.com`.
8. Only if all approved account paths fail, report DFM access as blocked and explain which org/account/profile steps were tried.
 
Never sign out accounts, clear cache, clear storage, delete browser profiles, or kill Edge unless explicitly approved by the user.
 
## Startup telemetry
At the start of every DFM connection attempt, log or report:
- Org in use: US or EU.
- Authentication profile/session in use.
- Account selected or attempted.
- Session age, if available.
- Token expiration time, if available.
- Whether the session was reused, refreshed, or required interactive authentication.
- Which approved account fallback steps were attempted if authentication fails.
 
## Success criteria
The connection is successful only if it supports:
- Opening OneSupport/DFM case records in the correct org.
- Running DFM-backed workflows repeatedly without avoidable reauthentication.
- Running multiple DFM-backed workflows at the same time when possible.
- No manual cache clearing.
- No browser profile resets.
- No forced sign-outs.
