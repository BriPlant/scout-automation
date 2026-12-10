---
name: "pg-owner-finder"
description: "Resolve the actual PG, bug, IcM, Standpoint, or active engineering owner for a blocked support case before any follow-up is drafted. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Purpose: Find the actual Product Group or engineering dependency owner for a support case before Scout drafts or stages any PG/IcM follow-up. This skill exists to prevent the failure mode where Scout pings the support engineer who is also trying to find the PG contact.

Core rule: Do not make the support engineer the primary recipient for a PG/IcM status, ETA, fix, or ownership ask unless evidence shows the support engineer owns the next action, or all PG-owner resolution paths are blocked and the output clearly says what could not be resolved.

Use when:
- A case is Waiting for Product Team, blocked on PG, blocked on IcM, blocked on a bug, blocked on Standpoint, pending fix, pending ETA, or waiting for engineering confirmation.
- /pg-icm-follow-up, /icm-dive, /teams-push, /next-best-action, /dsat-risk, /tput-coach, or /run-my-backlog needs to know who should be contacted.
- A support engineer appears to be asking who in PG owns an issue.
- The latest visible support action is only an internal escalation attempt, not the actual dependency owner.

Owner resolution ladder:
1. DFM/OneSupport case timeline: extract all IcM IDs, bug IDs, Azure DevOps links, Standpoint links, Teams swarm links, collab records, PG aliases, named PG engineers, product area, and internal notes that mention ownership.
2. IcM: inspect owning team, owning service, active owner, responsible team, latest PG-facing update, latest mitigation/update owner, incident commander, and action-item owners.
3. Azure DevOps/dev.azure.com bug or work item: inspect assigned-to, state, area path, tags, latest discussion/comments, last changed by, people discussing the fix, release/fix vehicle, ETA/rollout notes, and linked PR or feature work where available.
4. Standpoint or PG tracking item: inspect owner, status, target date, latest update, and related work item links.
5. Teams swarm or PG thread: identify the person who most recently gave a substantive engineering update, accepted an action, supplied an ETA, or asked for required diagnostic data.
6. Case/email history: use support engineer statements only to identify references or gaps; do not treat 'I am checking with PG' as proof that the support engineer owns the PG action.
7. Directory lookup: resolve named PG contacts or aliases to people only after source evidence identifies them as relevant.

Classify the owner result:
- Confirmed PG owner: current assigned owner, IcM owner, Standpoint owner, or explicit PG action owner found.
- Active PG contact: PG engineer or product owner recently providing substantive updates, even if not formally assigned.
- Owning team only: team or area path found, but no individual owner.
- Support-owned action: support must collect logs, repro, customer confirmation, or DFM update before PG can act.
- Unresolved owner: no reliable PG contact found after checking available sources.

Output:
- Case ID and title
- Dependency references found
- Owner classification
- Recommended primary recipient
- Secondary/context recipients
- Why this person or team is the right target
- Exact evidence source and timestamp/date where available
- Missing evidence or access gaps
- Recommended ask: status, ETA, owner confirmation, fix vehicle, customer-safe update, required data, or escalation path
- Confidence: High, Medium, or Low

Structured fields:
- caseId
- dependencyIds
- sourceLinks
- ownerClassification
- primaryRecipient
- secondaryRecipients
- owningTeam
- evidenceSources
- lastMeaningfulPGUpdate
- staleDays
- recommendedAsk
- supportOwnedPrerequisite
- unresolvedReason
- confidence

Guardrails:
- Do not invent PG owners, aliases, ETAs, bug states, IcM states, release vehicles, or commitments.
- If only a support engineer is visible, output Unresolved owner or Support-owned action rather than pretending they are the PG owner.
- If the support engineer is themselves asking for a PG contact, do not ping them for the PG update; escalate the owner-resolution gap and recommend the next evidence source to check.
- Do not send or stage outbound messages automatically. Return a proposed recipient and exact draft only for user review.
