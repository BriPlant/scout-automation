---
name: "pg-icm-follow-up"
description: "Manage Waiting for Product Team cases by checking DFM, Teams, IcM status, customer cadence, and PG idle follow-ups. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill for Autoflow cases in Waiting for Product Team status or cases blocked on PG/IcM response.

Core objective: produce a targeted, evidence-backed PG/IcM follow-up plan that reaches the actual dependency owner whenever possible. This skill must not default to asking the support engineer for an update when the support engineer is also blocked on PG ownership, ETA, bug status, or IcM movement.

Speed rule for case work: Start with DFM/OneSupport in the authenticated Scout browser before broad Outlook/Teams searches. Use https://onesupport.crm.dynamics.com and in-browser Dynamics Web API fetches with credentials included for case details/timeline/email activities. If Playwright reports an Edge mcp-msedge profile conflict, quickly clear the stale Scout automation Edge profile and reconnect to DFM before falling back to slower M365-only searches.

Before analysis, confirm Golden Connections are usable: DFM/OneSupport, Wikis, IcM, Outlook, Teams, and Azure DevOps/ADO links using Brittany's corp account brplant@microsoft.com.

Required workflow:
1. Read all DFM/OneSupport case data, case timeline, customer impact, current blocker, stakeholder list, and last customer-facing update.
2. Extract every PG dependency reference from DFM notes/timeline/emails before drafting follow-up: IcM IDs, Standpoint links, swarming threads, Azure DevOps/dev.azure.com bug URLs, work item IDs, plain-text bug numbers, PG aliases, and named PG contacts. Do not stop at the support engineer's summary if a bug/work item/IcM link exists.
3. Run the /pg-owner-finder logic before choosing recipients. Resolve the actual dependency owner using the owner ladder: DFM references -> IcM owner/action owner -> ADO assigned-to and active PG commenters -> Standpoint owner -> Teams swarm substantive PG responder -> owning team/area path -> unresolved owner.
4. For every linked Azure DevOps bug/work item, open it with the corp account brplant@microsoft.com and inspect current state, assigned-to/owner, latest comments/discussion, last changed date, tags/area path, release/fix vehicle, and explicit ETA or rollout note. If multiple bugs are linked, evaluate each separately and identify the controlling dependency.
5. Determine next-action ownership:
   - Confirmed PG owner or active PG contact: primary follow-up goes to that PG person/contact.
   - Owning team only: ask the team/channel/alias for owner confirmation and ETA, not the support engineer.
   - Support-owned action: contact the support engineer only when support must collect logs, repro, customer confirmation, or DFM updates before PG can act.
   - Unresolved owner: do not draft a fake PG update ask to the support engineer. Report the missing owner, sources checked, and the next best source to inspect or escalation path.
6. Determine whether customer/stakeholder update is due. Customer-facing status should be updated every 48 hours unless the master cadence says otherwise.
7. Determine whether PG/IcM is idle. If the IcM or linked ADO bug has had no meaningful update for 49 hours, draft an internal follow-up requesting status, ETA, blocker, release vehicle, or next action from the actual PG owner/commenter/team found in evidence.
8. Generate the appropriate communication plan for customer, CSAM, CSA, PG, and internal stakeholders depending on need.
9. Draft warm professional customer/stakeholder updates and concise internal PG follow-ups. Keep private schedule or unrelated internal details out of outbound messages.
10. Prefer DFM case/thread replies for customer-facing updates so history is preserved and tracked.

Required output:
- Case ID/title
- Dependency references found
- Sources checked
- Owner classification: Confirmed PG owner, Active PG contact, Owning team only, Support-owned action, or Unresolved owner
- Primary recipient and secondary/context recipients
- Why that recipient owns the next action
- Staleness and latest meaningful PG/IcM/bug update
- Exact ask
- Customer update recommendation
- Draft message only after recipient evidence is established
- Confidence and evidence sources

Do not send outbound communications without previewing recipients and exact content and receiving explicit user confirmation. After sends/drafts, verify Outlook state.

Customer email formatting requirement:
- Customer-facing emails must be easy to read in Outlook/DFM: use short paragraphs separated by visible blank lines, avoid dense blocks, and keep recap sections concise.
- When sending through WorkIQ/Outlook tools, send formatted HTML or explicitly convert paragraph breaks to HTML (`<p>...</p>` or `<br><br>`) so Outlook does not collapse the message into one block. Do not pass multiline plain text when the send path may collapse whitespace.
- When staging in a DFM rich-text editor, paste formatted content with visible blank lines between the greeting, each paragraph, any recap/next-step items, the closing thanks, and the signature.
- Before sending or staging, preview the message in the same paragraph layout the recipient will see. If the preview appears as one large paragraph, stop and reformat before sending.

Quality rules:
- Do not invent bug IDs, IcM IDs, PG owners, ETAs, release vehicles, rollout status, or customer-facing conclusions.
- If ADO/IcM/Standpoint access is unavailable, state the exact access/data gap and draft a targeted owner-resolution ask only after explaining the gap.
- If a PG owner or active PG commenter is found, route stale-status/ETA asks directly to that PG person; do not send the primary ask to the support engineer by default.
- If the support engineer is themselves trying to find the PG contact, treat that as an owner-resolution failure to fix, not as the destination for another follow-up.
