---
name: "cba"
description: "Could Become Aged flow: deep-dive support cases at or under 20 days old, predict which cases may age unnecessarily, identify waiting/PG/troubleshooting drivers early, and stage concrete DFM/Teams/customer/PG actions to accelerate closure. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


# /cba - Could Become Aged

Purpose: proactively review support cases that are at or under 20 days old and determine which could become aged unnecessarily. The flow must identify aging drivers early, act on the drivers, and accelerate every case toward closure even when aging may be unavoidable because of PG bugs, release timing, slow customer response, complex troubleshooting, mitigated/pending-fix cadence, or external dependencies.

Core principle: do not stop at risk labeling. Every CBA run must produce an AFTER-analysis action path: who needs to be contacted, through which channel, what exact next action is needed, and what draft or staged action is ready for Brittany to review.

## Trigger phrases
Use this skill when the user says CBA, Could Become Aged, could become aged, aging prevention, aged case prevention, cases that might age, review under 20 day cases, or asks to stop cases from aging.

## Inputs
Accept one or more of:
- A pasted case list.
- Case IDs.
- A DFM export or backlog table.
- A request to review Brittany's or an engineer's cases at or under 20 days old.
- Supporting charts, screenshots, CSVs, or time-and-motion status-days data.

If no case list is provided, ask for the case list or scope before proceeding.

## Required scope filter
Prioritize cases where case age is <= 20 days. Include cases slightly above 20 days only if the user asks or if they are useful as comparator examples.

## Baseline aging drivers from the Time & Motion chart
Treat these as high-risk wait drivers unless newer user data overrides them:
- Pending on PG: highest wait driver, about 23.4 average days.
- Waiting for information: about 17.5 average days.
- Mitigated: about 17.7 average days and likely to drift without closure pressure.
- Waiting for customer confirmation: about 15.4 average days.
- Troubleshooting: about 6.2 average days but high variance; complex cases can age if not deeply investigated early.
- Initial contact pending is low average wait but must still be watched for IR/first-contact risk.

## Required investigation for every case
Use DFM as source of truth. Deep-read the case, not just the case title/status.

For each case capture:
- Case ID, owner, age, severity, product/workload, customer, status, status reason, sentiment/risk if available.
- Full problem statement and current known failure mode.
- Last meaningful customer contact and whether the latest ask is specific/actionable.
- Whether support is waiting on customer info, confirmation, logs, repro, access, PG, IcM, release, mitigation validation, or internal owner response.
- What evidence already exists: RAIDs, activity IDs, request IDs, session IDs, trace IDs, timestamps/time zone, tenant/capacity/workspace IDs, DTM attachments, logs, repro steps, screenshots, HAR/Fiddler/network traces, Power BI/Fabric artifacts, Kusto pivots, Teams threads, email threads, IcM links, bugs, Standpoint/ADO links.
- Whether the current blocker is valid or avoidable.
- Whether the next action is owned by customer, support, PG, another engineer, manager/TAM/CSAM, or unknown.

## CBA classification
Classify each case into one primary risk bucket and optional secondary buckets:
- CBA-CustomerInfo: likely to age from waiting for information/logs/repro/customer action.
- CBA-CustomerConfirmation: likely to age after mitigation/resolution while waiting for confirmation.
- CBA-PGWait: likely to age from PG/IcM/bug/release dependency.
- CBA-TroubleshootingComplexity: likely to age because support has not yet isolated root cause or needs deeper telemetry/log analysis.
- CBA-MitigationDrift: mitigation or workaround exists but closure criteria/cadence is weak.
- CBA-OwnershipGap: right PG/contact/owner is unclear or the wrong person is being chased.
- CBA-ScopingGap: case lacks a crisp problem statement, 4Ws, impact, or actionable repro path.
- CBA-ClosureReady: case can likely be closed now or after a final confirmation push.
- CBA-UnavoidableAging: case may age for a legitimate reason such as release train, confirmed PG bug with no workaround, customer business timing, or external dependency; still require active cadence and closure pressure.

## Risk score
Score each case 0-100. Use a transparent short rationale.

Suggested scoring:
- +25 if Waiting for information or customer confirmation is current or emerging.
- +30 if Pending PG/IcM/bug/release dependency exists without a named active owner and ETA.
- +20 if case age is 15-20 days.
- +15 if no meaningful update in >= 3 business days.
- +15 if latest customer ask is vague, broad, or missing a deadline.
- +20 if troubleshooting evidence is insufficient for the claimed blocker.
- +15 if DTM/log/Kusto evidence exists but has not been analyzed.
- +15 if mitigation is available but closure criteria is not defined.
- +10 if severity/customer sentiment/escalation risk is elevated.
- -20 if closure is ready and only final tracked confirmation remains.
- -15 if PG owner, ETA, workaround, and customer cadence are all confirmed.

Risk bands:
- 80-100: Critical CBA - act today, high vigor.
- 60-79: High CBA - act within 1 business day, high cadence.
- 35-59: Moderate CBA - act within 2 business days, structured cadence.
- 0-34: Low CBA - monitor or close if ready.

## Recommended vigor and cadence
For every case, provide recommended vigor and cadence:
- High vigor: daily action until blocker moves; same-day Teams ping plus DFM-tracked customer/internal update when appropriate; manager/TAM/CSAM/PG escalation if idle > 2 business days.
- Medium vigor: action every 2 business days; clear deadline-based customer/PG asks.
- Low vigor: weekly or milestone-based cadence only when the dependency is genuinely unavoidable and documented.

Cadence must be specific: next touch date, channel, owner, exact ask, escalation threshold, and closure criteria.

## AFTER-analysis action flow
After identifying drivers, act on them through the right existing skill or direct workflow. Do not merely recommend action.

1. If customer information is missing:
   - Draft a DFM-tracked email through /follow-up-in-dfm.
   - Always include supportmail@techsupport.microsoft.com when sending support case emails so the message tracks to the DFM case.
   - Ask only for specific missing evidence with deadlines and explain why each item matters.
   - Include a closure path: if no response by the deadline, propose archive/closure if appropriate.
   - Never send externally without previewing who receives it and exact content, then waiting for explicit user confirmation.

2. If customer confirmation is blocking closure:
   - Stage a concise confirmation/closure email through /follow-up-in-dfm.
   - Use closure-safe wording: confirm mitigation, ask for any remaining impact by a date, and state planned closure if no issue remains.
   - Include supportmail@techsupport.microsoft.com.

3. If PG/IcM/bug/release is blocking:
   - Run or invoke /pg-owner-finder first to find the actual active PG, bug, IcM, Standpoint, or engineering owner. Do not default to the support engineer.
   - If an IcM exists or is suspected, use /icm-dive or /pg-icm-follow-up to determine whether the issue is cadence-only or actively blocked.
   - Stage a Teams ping using /teams-push to the right PG/contact with case ID, customer-safe context, current blocker, requested decision/ETA/workaround, and deadline.
   - If customer update is needed, stage a DFM-tracked customer update separately.

4. If troubleshooting complexity is the aging driver:
   - Run /troubleshooting for a deep case action plan.
   - Run /kusto when Power BI/Fabric telemetry, RAIDs, activity IDs, capacity IDs, refresh/query/rendering/failure traces, or backend diagnostics can materially narrow root cause.
   - Analyze DTM files/logs/attachments if referenced. Inspect available logs rather than assuming.
   - Produce exact next tests, telemetry pivots, likely root cause, and closure plan.

5. If scoping is weak:
   - Use /scoping to generate missing 4Ws, problem statement, repro path, impact framing, and a customer email plan.

6. If the case looks low-complexity or closure-ready:
   - Use /fruit for low-complexity waiting-state follow-ups or mitigated/pending-fix cadence.
   - Use /case-close when closure/resolution is approved and archive summary fields/classification are needed.

7. If DSAT/escalation risk appears:
   - Use /dsat-risk to identify recovery interventions and next safe communication.

8. If many cases share a repeat driver:
   - Use /case-patterns-to-product-fixes, /km-gap-finder, or /toil-hunter to convert repeated aging drivers into product fixes, KM gaps, automation, or templates.

## Right-contact rule
Always identify the right contact before drafting follow-up:
- For PG waits, find actual PG/bug/IcM/Standpoint owner or active engineer first.
- For customer waits, identify the latest customer sender, customer technical contact, TAM/CSAM if present, and whether the engineer should ask customer, TAM, or both.
- For internal waits, identify the named owner from DFM notes, Teams threads, IcM, or bug history.
- If contact resolution is ambiguous, ask Brittany before staging a ping/email.

## Required output format
Return a CBA dashboard/table with these columns:
- Priority
- Case
- Age
- Current status/status reason
- CBA risk band and score
- Aging driver(s)
- Why this might age
- Avoidable vs unavoidable
- Right owner/contact
- Evidence checked
- Recommended vigor/cadence
- Next action staged
- Closure path

Then provide an action queue grouped by channel:
- DFM-tracked customer emails staged for review.
- Teams pings staged for review.
- PG/IcM follow-ups staged for review.
- Troubleshooting/Kusto deep dives needed or completed.
- Closure-ready cases.

## Drafting standards
- Drafts must be specific, concise, and action-oriented.
- External customer drafts must be customer-safe and must not expose internal telemetry, PG names, internal-only bug details, confidential notes, or private user data.
- Teams/internal drafts may include internal context needed to move the case but should still be professional and minimal.
- Any outbound message must be previewed with recipients and exact content before sending. Do not send without explicit confirmation.

## Definition of done
A /cba run is complete only when:
- Every in-scope <=20 day case has a CBA classification, risk score, and cadence recommendation.
- Every high/critical risk case has an AFTER-analysis action staged or a clearly documented blocker.
- PG waits have an identified right owner/contact or an explicit owner-resolution blocker.
- Troubleshooting-complexity cases have concrete Kusto/log/DTM/repro next steps or completed analysis.
- Customer-wait cases have a specific DFM-tracked follow-up draft or closure-confirmation draft.
- Closure-ready cases have a proposed closure path.
- Brittany can approve the staged actions without needing to rediscover context.
