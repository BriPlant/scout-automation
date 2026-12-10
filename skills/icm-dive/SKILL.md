---
name: "icm-dive"
description: "Deep-dive support cases with IcM/PG dependencies to classify cadence-only versus active-blocked IcMs, confirm ETAs, owners, and update cadence. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Use this skill when support cases are pending PG/IcM, waiting for product team, mitigated by upcoming fix, or need IcM-specific triage.

Core objective:
- Determine whether each case is in confirmed cadence-only mode or actively blocked on PG/IcM/customer/engineering input.
- Resolve the actual dependency owner before recommending any follow-up.
- Cadence-only means the IcM/PG work item has a confirmed owner, confirmed status, confirmed upcoming ETA or rollout target, and no missing customer/support data. These cases should receive only twice-weekly customer updates unless the ETA/status changes.
- Active-blocked means anything is still missing or moving: data from customer, repro/logs from CSS, ETA from PG, PG owner confirmation, IcM status, bug/work item status, rollout validation, or customer confirmation after a fix. These need targeted follow-up, not generic cadence updates.

Source of truth:
- DFM/OneSupport case data is primary above all other sources.
- IcM, PG threads, Azure DevOps/dev.azure.com bugs, Standpoint, Teams swarms, and internal chats are required supporting sources for product-team dependency cases.
- Outlook/customer emails are backup/context and must not override DFM.
- Use Edge/DFM signed in as brplant@techsupport.microsoft.com for DFM.
- Use Brittany's corp account brplant@microsoft.com for IcM, Standpoint, Teams, Wikis, and Azure DevOps/ADO bug links.

Required workflow:
1. Pull live DFM case record, timeline notes, emails, attachments, related collabs, and any IcM/PG references.
2. Identify every IcM, bug, work item, Standpoint item, PG thread, swarming thread, or collab mentioned. Treat Azure DevOps URLs and plain-text bug IDs in case notes as required evidence, not optional context.
3. Run /pg-owner-finder logic for every dependency before selecting a contact. Capture dependency ID/link, owner/team, current state, last PG/customer/engineer movement, ETA/rollout target, customer-facing update availability, and missing evidence.
4. For every linked ADO bug/work item, open the bug with the corp account and inspect current state, assigned-to/owner, latest comments/discussion, last changed date, area path, tags, release/fix vehicle, and any ETA or rollout note. If there are multiple bug IDs, check all of them before choosing an owner or drafting an update.
5. Choose the next-action owner from evidence, prioritizing the actual PG bug owner, active PG commenter, IcM owner/action owner, or Standpoint owner. Do not default the PG/ETA ask to the support engineer when a linked dependency shows a PG person or team. The support engineer may be included for awareness only when useful.
6. If no PG owner is found, classify as Unresolved owner and list the sources checked plus the next source/escalation path. Do not convert unresolved PG ownership into a generic support-engineer ping.
7. Classify the case as Cadence-only, Active PG/IcM blocked, Active customer blocked, Active engineer blocked, Ready to close, or Unresolved PG owner.
8. Generate a case-specific action plan with who to contact, where to contact them, what to ask, and a ready-to-send internal or customer-safe template only after the owner classification is complete.
9. For customer updates, keep details customer-safe and never reveal private internal-only data. For internal asks, be direct and include the exact missing item, linked bug/IcM reference, current stale status, and requested ETA/owner/action.
10. Include links to relevant Microsoft Learn docs, internal Wiki/TSG search links, and IcM/bug references when available.
11. Output a dashboard or concise table with: case ID, case title, IcM/bug/collab references, confirmed ETA, classification, owner classification, blocker owner, next action, update cadence, and template.

Quality rules:
- Do not invent IcM IDs, bug IDs, PG owners, ETAs, rollout status, or customer-facing conclusions.
- If IcM, ADO bug, Standpoint, or PG access is unavailable, state the exact access/data gap.
- Do not send updates automatically; preview exact recipients/message and wait for explicit user confirmation.
- Customer-facing emails must be easy to read in Outlook/DFM: use short paragraphs separated by visible blank lines, avoid dense blocks, and keep recap sections concise.
- When sending through WorkIQ/Outlook tools, send formatted HTML or explicitly convert paragraph breaks to HTML (`<p>...</p>` or `<br><br>`) so Outlook does not collapse the message into one block. Do not pass multiline plain text when the send path may collapse whitespace.
- When staging in a DFM rich-text editor, paste formatted content with visible blank lines between the greeting, each paragraph, any recap/next-step items, the closing thanks, and the signature.
- Before sending or staging, preview the message in the same paragraph layout the recipient will see. If the preview appears as one large paragraph, stop and reformat before sending.
