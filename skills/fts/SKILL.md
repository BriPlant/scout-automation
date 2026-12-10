---
name: "fts"
description: "Run the FTS (Follow the Sun) case handover flow for Power BI/Fabric support cases using provided case IDs, validating transfer eligibility and recommending receiving engineers from schedule and assignment-capacity sources. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


# FTS Skill: Run FTS Flow

Use this skill when the user says "run FTS flow", asks to process FTS cases, Follow the Sun handovers, case transfer validation, regional handover, FTS validation, or similar terms.

## Purpose
Process a user-provided list of support case IDs for Follow the Sun (FTS) handover. The user must already have JIT/access to the cases. For each case, validate whether FTS should happen and recommend who should receive the case, using the current case facts, the main support schedule, and the SR Ownership assignments dashboard as sources of truth.

The common denial/pushback checks below are a refinement to the existing FTS validation flow. They do not change the overall purpose of the skill: still validate FTS eligibility, recommend receiving engineers only for valid handovers, and explain why invalid or incomplete cases should not be handed over yet.

## Tags / concepts
FTS; Case Handover Process; FTS Guidelines; Follow the Sun; Case Transfer Policy; Microsoft Fabric Support Process; Case Transfer; FTS Validation; Case Handover; Support Shift Transfer; FTS Workflow; FTS Leads Process; Regional Support Coordination; Power BI Support.

## Required inputs
- A list of case IDs from the user.
- The user must already have JIT/access to those cases.
- If no case IDs are supplied, ask the user for the list before proceeding.

## Primary output
Produce two clear sections:
1. **Cases to hand over** — case ID, validation reason, target region, recommended receiving engineer, rationale from schedule/capacity/product fit, and any required FTS/customer note.
2. **Cases not to hand over** — case ID and concise denial/rejection reason, prioritizing customer experience.

Always call out non-compliant or weak FTS requests explicitly, with the exact reason the receiving lead is likely to deny or push back.

## Core investigation expectation
Do **not** stop at the visible FTS form. Blank FTS fields, BPF still at **First**, missing Status Summary, or incomplete transfer reason are signals to dig deeper into the linked case, not final decision reasons by themselves.

When FTS metadata is incomplete, continue investigating until you can make the best possible eligibility and routing decision from available evidence:
- Open the linked **Service Request** record, not only the FTS record.
- Review case details, customer contact/FQR state, severity/24x7 flags, status/wait state, owner, support region, SAP/top skill, product area, and title.
- Review case timeline/notes/activities/email summaries for current status, last customer/Microsoft action, customer availability, logs requested/received, mitigation, active troubleshooting, PG/IcM/collab dependencies, and the exact next action.
- Open linked IcM/collaboration records when present and relevant.
- If DFM fields are sparse, use available case notes, activities, Teams context supplied by the user, and related source systems before concluding data is missing.
- Only use **Needs correction before handover** when the deeper case investigation still cannot establish required facts, or when the FTS fields must be corrected for assignment even though the case itself may be valid.

If case facts show the transfer is valid but the FTS form is incomplete, recommend the handover and the receiving owner/region anyway, then list the required FTS cleanup as a required note/action. Do not reject solely because the BPF is at First or the summary appears blank.

## Sources of truth
Use both sources before recommending an owner:
1. **Main schedule** — refresh and understand who is actually online/in shift before suggesting an engineer. Do not recommend someone who is not in shift.
2. **Fabric / SQL BI Command Center - Power Apps dashboard** — use the dashboard to see current same-day assignment counts before suggesting an engineer:
   - URL: https://sbamanager.crm.dynamics.com/main.aspx?appid=b85cfe1f-4df9-ef11-be21-0022480a0163&pagetype=dashboard&id=9a42f45c-7f8e-f011-b4cc-6045bd0826cf&type=user
   - Main charts/views to inspect under **My Views**:
     - Fabric Platform - SR Ownership From Assignments Today
     - Power BI - SR Ownership From Assignments Today
     - SQL BI - SR Ownership From Assignments Today
   - The chart means same-day related service request assignments by engineer and severity. Use it as capacity signal.

## Capacity / routing rules
- Try not to give anyone more than 3 cases in a day.
- Prefer not to give anyone more than 2 cases when other suitable in-shift reps are available.
- No one should receive more than 2 cases until all eligible EST reps have 2 cases, before moving to PST reps.
- Prefer Fabric cases to Fabric reps.
- Prefer Power BI cases to Power BI reps.
- Consider severity mix, not just total count.
- Never assign directly to an engineer without a valid FTS.
- When the receiving region is swarmed by high-severity volume, expect assignment delays and be stricter about whether the case truly needs FTS now.
- If schedule or capacity data cannot be accessed after trying, still provide the best target region/product routing from case facts and clearly mark owner recommendation as blocked by missing schedule/capacity data.

## FTS validity checks
For each case, open/review the case facts and validate that handover is truly appropriate.

FTS is generally valid when:
- The customer approved, requested, or clearly needs transfer for time-zone alignment or continued engagement.
- The customer expects a next action from Microsoft and transfer is in the customer's best interest to preserve momentum.
- An actual call, meeting, live troubleshooting, or active Microsoft action is needed to carry the case forward during the receiving region's hours.
- For 24x7 Sev A/B, the customer has explicitly confirmed 24x7 availability and is available to continue troubleshooting.
- The case is a valid Sev A with ongoing active troubleshooting.
- FQR and customer contact have happened before transfer.
- Case notes are current with everything done, current status, action plan, next contact, target region, and working hours.
- Point of contact, phone number, and email are clearly captured for Sev A handover.
- FTS summary is fully filled out and accurate, or the linked case has enough evidence to reconstruct the summary and the FTS only needs cleanup before assignment.
- If the transfer is based on customer working hours, the notes clearly state the actual working hours/availability and why there is not enough overlap with the current region.
- If the customer explicitly requested a receiving region, that request is documented in notes and tied to availability or support-continuity need.

FTS is not valid / should be rejected when:
- The case is 24x7 but the customer did not explicitly request/confirm 24x7 support; validate availability and remove the flag if needed.
- The case is 24x7 but the customer is not available 24x7; remove the 24x7 flag.
- Sev B/C non-24x7 has no production impact and can wait until next business day.
- Sev B/C non-24x7 only has a next contact commitment outside current working time but no true need for regional transfer.
- The issue is mitigated and customer is only monitoring.
- The issue is mitigated and customer is waiting for RCA or PG/IcM update.
- The issue is mitigated and customer is waiting for further Microsoft investigation that does not need live regional action.
- There is an active escalation but the case severity and IcM severity are mismatched, especially case is 24x7 but IcM is not.
- Sev A is parked; it should have clear notes and internal title marked parked Sev A with expectations set, not FTS unless active troubleshooting resumes.
- The case has a Sev 3 IcM pending PG and no active troubleshooting.
- Transfer is being attempted immediately after Initial Response only; the engineer who met IR is expected to progress the case.
- Transfer is being attempted immediately after assignment for an issue in scope.
- Only a single discrete action is needed, such as tenant migration; make a collaboration and FTS the action instead of the whole case.
- The handover is to the same region; engage a TA instead of using FTS.
- FTS has no summary and deeper case investigation cannot establish current status, customer availability, and next action.
- FTS does not need the next region; skip it until it points to the correct region.

## Common denial / pushback patterns to enforce
These patterns are an additional compliance lens for the existing FTS validity checks. Use them to explain weak, incomplete, or non-compliant requests; do not let them replace the broader case review, schedule/capacity check, or customer-experience judgment.

- **Pending customer action is not FTS-ready.** If the next action is waiting on the customer, customer logs, confirmation, reproduction, availability, or a response, do not hand over the case. Ask the current engineer to loop the receiving engineer/lead only if the customer comes back during that region's hours.
- **Unclear next action is not FTS-ready after deeper review.** If neither FTS fields nor linked case facts show exactly what the receiving engineer should do next, reject or hold the FTS until notes are updated with current status, completed work, blocker, next action, and expected customer touchpoint.
- **Overlap with customer hours weakens FTS.** If the case has already been worked successfully in the current/source region's business hours, or there is significant overlap with the customer's stated hours, do not transfer unless the customer explicitly requested the target region and that request is documented with clear availability constraints.
- **Customer time-zone details must be documented or discoverable in case facts.** When a lead asks why transfer is needed, the answer should be in the case/FTS notes already: customer working hours, call availability, time-zone constraint, and whether expectation management was done. If missing from FTS, look in case notes/activities before marking non-compliant.
- **Missed or stale customer meeting requests are not a transfer reason by themselves.** If the customer asked for a call time that already passed, or expectation management is missing, the next action is to reset expectations and schedule correctly, not simply FTS.
- **Support region transfer field must be filled.** If the FTS/DFM transfer-to support region is blank or wrong, automatic assignment cannot proceed. If the case facts make the target clear, recommend the right target region and list this as a required correction.
- **Required evidence/logs must be requested or attached.** If the next action is log analysis and the relevant logs are not on the case and have not been requested, do not hand over as active troubleshooting. Next action is to request/collect logs.
- **Resolved or mitigated issues must be withdrawn.** If the SE/customer confirms the issue is resolved or mitigated, disregard/cancel the FTS unless a new active issue remains.
- **Severity must be validated.** For Sev A/Sev 2-driven handovers, confirm the high severity is still valid and, when applicable, that Sev 2 IcM/PG escalation is confirmed. If severity is lowered or not confirmed, re-evaluate FTS need.
- **Wrong support area/SAP should not be transferred as the main case.** If the issue belongs to another team such as Data Factory, Gateway, SQL BI, or another SAP, route to the correct team or create a collaboration first. Do not FTS the main case to Power BI/Fabric unless the case is clearly in scope.
- **Use collaboration for cross-team or single-action asks.** If the investigation needs a specific team to validate one part, such as whether Dataflow refresh works outside a Data Pipeline, use collaboration unless it is determined the whole issue belongs to that team.
- **Receiving lead capacity matters.** If the receiving lead says there is no one available due to Sev A/RS volume, prioritize only valid active troubleshooting cases and avoid pushing borderline Sev B cases.
- **Warm handover expectation for Sev A.** A Sev A or customer-requested extended support case should have a warm handover when possible. If warm handover is unavailable, document why and what the receiving region should do.

## Customer communication rules
- Engineers' working time should be communicated in the signature, not in a blunt standalone statement like "MY WORKING HOURS...".
- On first customer contact, confirm the customer's working time, set expectations based on severity, and transfer only if it is in the best customer interest.
- Customers must be contacted and FQR completed before transfer.
- If customer requests a meeting at the receiving region's FTS time, set expectation that the receiving engineer may need to reschedule.
- No prescheduled meetings until all engineers are online.
- Before transferring, set expectation with the customer that the case is being transitioned and someone will reach out during the target time zone.
- Example language: "Hi Customer, I have requested your case to be transferred to align better with your time zone request. Someone will be reaching out to you during that time zone."
- Keep customer-facing wording concise, safe, and customer-experience focused.

## Sev A/B 24x7 rules
- Validate the 24x7 flag. If customer is not available 24x7, remove the flag.
- Sev A transition should have warm handover if possible. If warm handover is not possible, document it in case notes and set expectations with the customer.
- Before handover, notes must include status, action plan, next contact, region, and working hours.
- FTS must be fully filled out and accurate; if it is not, inspect the linked case and produce a required cleanup note instead of stopping early.
- Customer must confirm availability to continue working.
- All Sev A handovers must be in FTS.
- Customer must understand Severity A before transition and be available for ongoing troubleshooting.
- If Sev A has no active troubleshooting, lower severity before end of shift. If customer refuses to lower, engage TA.

## Regional FTS handover windows
- EMEA -> Americas: 15:00 UTC.
- Americas -> APAC: early 23:00 UTC, late 01:00 UTC.
- APAC -> IST: early 07:00 UTC, late 09:00 UTC.
- IST -> EMEA: 12:00 UTC / 17:30 IST.
- If a case is added outside the window, ping the lead for assignment because the list may not be monitored until the next timeframe.

## TA / FTS Lead validation
- Power BI FTS View must be cleared daily by end of each region's shift.
- FTS without Summary should be deactivated by the transferring-region TA before shift end only after checking whether the linked case has enough current handover data to complete the summary.
- FTS notes should follow the aligned FTS template.
- For regional alignment, customer's working hours must be confirmed and clearly added to FTS notes.
- FTS lead validates transfer need before sending FTS to next region.
- FTS business process flow flag should be on **Select Resource** before going to next region, but if it is still at **First**, inspect the linked case to decide whether the request is valid and what cleanup is needed.
- FTS that does not need next-region engagement should be skipped until it points to the right region.
- Rejected FTS must include a clear rejection reason on the FTS and the case.

## BI Customer Helpline rules
Use the helpline only for genuine urgent 24x7 continuity needs, such as parked Sev A critical cases where customer may require help before next update or true follow-the-sun Sev A engagement. Do not use it for convenience, leave, non-critical backup, broadcasting status, or as a substitute for formal handover. If used, explain expectations to customer, remove helpline from further emails once an engineer picks up, and document involvement in case notes.

## Efficient operating flow
1. Confirm case IDs are provided.
2. For each case, open the FTS record and collect visible FTS metadata: status, BPF stage, transfer reason, regions, current resource, transfer-to resource, customer availability, callback time, summary, acknowledgements, and rejection reason.
3. If the FTS record is incomplete, still open the linked Service Request and collect deeper case facts: severity, 24x7 flag, customer availability/working hours, FQR/contact status, current issue state, production/business impact, active troubleshooting status, mitigation/RCA/PG/IcM waiting state, IcM severity/status, next action needed, current owner, region requested, support region transfer-to field, product area/SAP, required logs/evidence, and FTS summary completeness.
4. Review timeline/notes/activities/email summaries and linked IcM/collaboration records as needed to determine whether there is a real Microsoft next action during the receiving region's hours.
5. Apply the common denial/pushback patterns as an additive compliance check before treating the FTS as valid.
6. Refresh/read the main schedule and identify eligible online/in-shift reps by region/time zone and product area.
7. Open/read the Fabric / SQL BI Command Center dashboard and inspect the three SR Ownership From Assignments Today charts to determine same-day assignment counts and severity mix.
8. Decide valid vs not valid FTS using the full rules above. Do not make **BPF First** or blank summary the sole deciding reason.
9. For valid cases, recommend receiving engineer using schedule, product fit, regional routing, and capacity rules. Include required FTS cleanup if the request is valid but the form is incomplete.
10. For invalid cases, provide a precise denial reason and the next best action, such as remove 24x7 flag, lower severity, engage TA, wait for business day, request customer/logs, fill target region, use collaboration, route to correct SAP/team, or document PG/IcM wait.
11. Output a concise handover plan with no raw noisy dumps.

## Output format
Use concise tables when helpful:

### Cases to hand over
Columns: Case, Product, Severity, Why valid, Target region, Recommended owner, Capacity/schedule rationale, Required note/action.

### Cases not to hand over
Columns: Case, Reason not valid, Evidence signal, Next action.

### Needs correction before handover
Use this section when the case may be valid after cleanup but is currently non-compliant. Columns: Case, Missing/incorrect item, Why it blocks FTS, Required correction.

### Capacity notes
Briefly summarize who is online, who is at/near capacity, and any product/region constraints used in recommendations.

## Important behavioral constraints
- Do not fabricate access, schedules, assignment counts, or case facts. If a source cannot be accessed, say what is blocked and what is needed.
- Prioritize customer experience over process convenience.
- Do not use BPF stage, blank FTS summary, or visible FTS fields alone as the final decision unless deeper case data is inaccessible or still insufficient.
- Do not send customer emails, Teams messages, or update visible case content without showing the exact content/recipients and getting explicit user confirmation first.
- For support-case follow-up emails, respect existing user preferences: check internal title for NOAUTO first; if present, do not generate or send follow-ups. Include supportmail tracking alias and case owner when applicable. Brittany must not sign as another person.
