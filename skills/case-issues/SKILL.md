---
name: "case-issues"
description: "Review provided engineers' support cases for meaningful closure acceleration, flag process gaps, and drive troubleshooting, PG/IcM, meeting, TA, and note-quality actions. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


# /case-issues

Use this skill when the user provides one or more engineers, queues, case IDs, or case lists and wants a case-issues review focused on whether each case is progressing well and what concrete action could move it toward closure sooner.

## Goal
Produce a case-by-case review that is more than a case-handling audit. For every case, identify the strongest next action that meaningfully advances resolution, closure, customer alignment, product-team accountability, or ownership clarity.

## Required identity and data source
- For DFM/OneSupport case work, use the techsupport identity `brplant@techsupport.microsoft.com` when authentication choice matters.
- Treat DFM as source of truth for case state, status, ownership, emails, notes, linked IcMs/bugs, problem statement, customer impact, and next-action history.
- If a case cannot be accessed, report the access issue and do not infer details.

## Inputs
Accept any of the following:
- Engineer names and their assigned case lists.
- Raw case IDs.
- Exported backlog tables or pasted case summaries.
- A queue/team scope with explicit permission to inspect the relevant cases.

If no case IDs or engineer scope is provided, ask the user for the engineer names, case IDs, or backlog export to review.

## Workflow
1. Normalize the case list by engineer and case ID.
2. Deep-dive each case in DFM before judging it:
   - Current status and substatus.
   - Age and recent activity timeline.
   - Customer communications and latest ask.
   - Internal notes, action plan, troubleshooting evidence, and next step.
   - Problem statement quality and 4 Ws where relevant.
   - Linked IcM, bug, RAID, PG owner, product team thread, or other engineering dependency.
   - Meetings, call notes, TA involvement, and scheduled/follow-up commitments.
3. Decide whether the case is progressing well.
4. For each case, identify one or more meaningful movement actions, not generic advice.
5. If the case is in Troubleshooting or clearly needs technical investigation, launch the full troubleshooting skillset by using the `/troubleshooting` workflow before finalizing the recommendation. Use Kusto/backend telemetry, Wikis/TSGs, similar cases, IcM/bug evidence, and product diagnostics as appropriate for the product area.
6. If the case is blocked on PG/Product Team, validate whether a prominent IcM/bug/RAID/product-tracking artifact is linked or clearly documented. If Product Support/Product Specialist/PS is mentioned but no IcM, bug ID, RAID, or explicit PG owner is prominent, call that out as an issue.
7. If the case appears ready for closure, prepare closure-driving guidance and, when appropriate, use `/case-close` only after user approval.
8. If follow-up communication is needed, draft review-ready text only. Do not send customer emails, Teams pings, DFM replies, or calendar invites without explicit user confirmation.

## Mandatory callouts
Call out these issues explicitly when found:
- Missing, thin, stale, or non-actionable case notes.
- No clear next action, owner, ETA, or customer-facing plan.
- Troubleshooting status without recent technical evidence or a concrete hypothesis/test plan.
- PS/Product Support/Product Specialist/PG dependency mentioned but no prominent IcM, bug ID, RAID, or product owner link on the case.
- Pending meeting notes, missing call summary, or unrecorded customer agreement from a recent call.
- A TA call or technical advisory call appears needed but is not scheduled.
- Customer waiting without a meaningful update or closure path.
- Stale PG/IcM/bug dependency without follow-up cadence or owner accountability.
- Case could be closed but lacks archive summary, symptom/root-cause classification, customer confirmation, or final safe closure note.
- Problem statement, scope, impact, repro, timestamps, tenant/capacity IDs, or diagnostic artifacts are missing where required.

## Output format
Group results by engineer when engineer ownership is known. For each case, provide:
- Case ID and short issue title.
- Progress health: `Good`, `At risk`, or `Stalled`.
- Why it is classified that way, based on evidence from DFM/customer/internal notes.
- Issues found, using direct and specific language.
- Best next action to move the case toward closure sooner.
- Draft action text when useful, such as a customer update, DFM note, PG/IcM follow-up, TA scheduling ask, or internal owner ping. Mark all drafts as review-only.

## Scoring guidance
- `Good`: case has current notes, clear owner, clear next step, recent movement, and a plausible closure path.
- `At risk`: case has some movement but has a gap that could delay closure, create DSAT, or let ownership drift.
- `Stalled`: no meaningful recent progress, no accountable next step, missing critical notes/evidence, stale PG dependency, or blocked troubleshooting.

## Style
- Be concise but evidence-backed.
- Prioritize movement over critique.
- Avoid vague recommendations like "follow up" unless the exact recipient, ask, and closure impact are stated.
- Preserve original case/email subjects when drafting case-related replies.
- Keep customer-facing drafts safe and do not expose internal-only identifiers, private calendar details, or confidential investigation notes unless appropriate for the customer and approved by the user.
