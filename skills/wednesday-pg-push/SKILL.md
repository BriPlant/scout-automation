---
name: "wednesday-pg-push"
description: "Wednesday Aggressive Approach flow for PG/IcM-blocked engineer cases: review JIT-requested cases, identify PG blockers, summarize IcM needs, and stage owner Teams pings when PG updates are stale. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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
- WWDFM/EUDFM identity lock (mandatory): if this flow touches both WW + EU DFM contexts, keep both on `brplant@techsupport.microsoft.com` for consistent support-user resolution.
- If WW resolves under any other account, switch back to `brplant@techsupport.microsoft.com` before continuing case analysis.
- For this flow, WWDFM and EUDFM must authenticate as `brplant@techsupport.microsoft.com`; do not use `brplant@microsoft.com` or `brplant@techsupport.com` for DFM auth.
- Interactive-auth guardrail: interactive auth is allowed only after session validation and token refresh both fail; capture and report the exact reason.
- Required telemetry on every flow start (including secondary flows):
  - `auth_mode`: `reused` | `refreshed` | `interactive`
  - `dfm_profile_id`
  - `dfm_context_id`
  - `dfm_org`: `US` | `EU`
  - `interactive_reason` (required when `auth_mode=interactive`)


Run the Wednesday Aggressive Approach PG push flow for Brittany's engineers.

Goal:
Identify cases owned by Brittany's engineers where progress is blocked by Product Group, IcM, bugs, or engineering dependencies, then produce a per-engineer chart and stage review-only Teams pings for stale PG/IcM updates.

Non-negotiable accuracy rule:
If a case has a linked IcM, open/read the IcM itself and use the latest IcM comments/discussion as the source of truth for current status and next action. DFM metadata, IcM link rows, or old DFM notes alone are not enough. If the latest IcM comments cannot be read, explicitly mark the case as blocked on IcM-read access instead of guessing or drafting a stale PG ping.

Scope:
- Start from the cases Brittany requested JIT for, limited to cases that belong to her engineers.
- Focus on cases in Waiting for Product Team, Pending PG, IcM/Bug dependency, engineering investigation, product limitation, service issue, confirmed defect, or similar PG-blocked states.
- Do not spend time on cases that are purely customer-waiting, closure-ready, normal troubleshooting, or unrelated to PG/IcM unless they also have a current PG dependency.

Required workflow:
1. Establish DFM/Dataverse access if needed using the approved connection flow.
2. Determine the current JIT-requested case set and filter to Brittany's engineers' cases.
3. For each case, inspect DFM case details, status, latest notes, customer email thread, PG/IcM/bug references, and any linked product-team dependency.
4. Identify whether the case is currently PG-blocked and why.
5. If an IcM is referenced, open/read the IcM directly, including latest comments/discussion. Understand:
   - current owner or responsible PG/engineering contact,
   - current status and severity,
   - latest PG/engineering comment and exact ask,
   - customer-impact summary,
   - last meaningful PG/owner comment date,
   - next expected action or missing update,
   - whether CSS/support has an action or is waiting on PG.
6. Use the latest IcM comment to decide the action. Examples:
   - If IcM asks for CLOB max sizes, slow-vs-fast CLOB differences, sample data, or private build testing, chart that exact ask as the engineer/customer next action.
   - If IcM says to ping Brittany only if the customer does not want to involve Snowflake, chart that conditional action and do not draft a PG chase.
   - If IcM says fix rolled/deployed, chart case-owner validation/retest guidance, not PG follow-up.
   - If PG acknowledged/responded within 3 business days, chart monitor/no action until threshold.
7. If PG/IcM has not posted a meaningful update in 3 or more business days after reading the latest IcM comments, find the current IcM owner or best PG owner and draft a Teams ping asking for the needed update.
8. Keep all Teams pings review-only. Do not send messages without Brittany's explicit approval.
9. Use Brittany's preferred style for pings: concise, direct, no em dashes, and focused on case movement.

Important Wednesday correction rules:
- If PG/IcM says a fix has already rolled or deployed, do not draft a PG ping. Mark the case as case-owner validation/customer confirmation needed. The recommended action should ask the case owner to verify the fix status and update the customer or close/mitigate accordingly.
- If PG acknowledged or responded on an IcM within the last 3 business days, do not draft a stale-PG follow-up. Note the recent PG acknowledgment and set the next action to monitor until the 3-business-day threshold is met.
- For cases like 2609100040005320 or 2606230040004867 where PG states the fix rolled, the next action is case-owner validation, not PG ping.
- For IcM 21000001842261, where PG acknowledged recently, no follow-up is needed until 3 business days pass.
- For case 2605140040008725, latest IcM asks about CLOB column max data sizes, slow-vs-fast CLOB differences, possible sample CLOB data for repro, and private Power BI Desktop testing with InitialLOBFetchSize. Chart those asks, not a generic PG ping.
- For case 2606150040011029 / IcM 51000001118165, latest IcM asks to ping Brittany if the customer does not want to involve Snowflake. Chart that condition, not a generic PG ping.

Output format:
Create one chart per engineer with these columns:
- Engineer
- Case ID
- Customer / brief issue
- PG/IcM blocker status
- IcM or bug link
- Latest IcM/PG comment summary
- IcM owner / PG owner
- Last PG update age
- Outstanding needful
- Recommended next action
- Teams ping needed? yes/no
- Draft Teams ping, if needed

Teams ping draft requirements:
- Address the IcM owner or PG owner.
- Include the case ID and IcM/bug ID/link when appropriate.
- State the specific update needed, for example ETA, investigation status, mitigation, next engineering action, or customer-facing guidance.
- Mention that the case is blocked on PG/IcM update if accurate.
- Do not reveal private calendar, travel, or unrelated personal data.
- Do not send automatically.

Escalation logic:
- If no IcM owner is clear, use PG owner finder or case/IcM evidence to identify the most likely owner, and mark uncertainty explicitly.
- If the IcM is active but has clear next action from support/customer, do not ping PG. List the support/customer action instead.
- If the IcM is stale and ownership is ambiguous, draft a neutral ping asking who currently owns the update.
- If the case has no IcM but appears PG-blocked, identify the bug, PG thread, DFM PG engagement, or missing escalation path and recommend the next PG-owner-finding action.
- If PG has recently acknowledged within 3 business days, mark follow-up as not due yet.
- If PG says the fix rolled, move action to case owner validation, not PG follow-up.

Final response:
Summarize the number of reviewed cases, number of PG-blocked cases found, number of stale PG/IcM updates, and number of review-only Teams pings drafted. Then present or link the per-engineer charts and clearly state that no Teams messages were sent unless Brittany explicitly approved sending.
