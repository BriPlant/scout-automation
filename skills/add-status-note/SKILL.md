---
name: "add-status-note"
description: "Deep-dive DFM cases, generate readable status notes, and save approved notes with rich-text spacing and evidence-specific aging/blocker history. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Purpose:
Deep-dive support cases for a specified engineer and prepare DFM-ready status notes. The user will provide an engineer name and a list of case IDs. Use DFM as the source of truth wherever available, but full DFM email-thread and relevant Teams/Outlook conversation review is mandatory supporting evidence whenever available. Never invent unsupported details.

Required DFM connection behavior:
- Before DFM access, load and follow the `connecting` skill.
- DFM/OneSupport authentication must try both approved accounts before failing: `brplant@microsoft.com` and `brplant@techsupport.microsoft.com`.
- If a working existing DFM session uses either approved account, reuse it.
- If Microsoft sign-in appears, allow the user reasonable time to complete authentication. Do not fail the task immediately just because an auth page is displayed.
- If one approved account fails or lands in the wrong tenant/account context, try the other approved account before declaring DFM blocked.
- Never use `brplant@techsupport.com` for DFM/OneSupport.
- Never sign out, clear cache/storage, delete profiles, or reset sessions unless the user explicitly approves.

Inputs expected from user:
- Engineer name or alias.
- One or more support case IDs.
- Optional note style or audience preference.

Core workflow:
1. Confirm scope from the user's provided engineer and case list. If case IDs or engineer identity are ambiguous, ask for clarification before proceeding.
2. Establish or reuse DFM/Dataverse authentication/connection by following the `connecting` skill and the required two-account fallback above. If DFM access fails, retry through the approved account fallback and allow interactive authentication time. If still unavailable after both accounts have been tried, use Outlook, Teams, and other available supporting sources to identify evidence gaps, but clearly mark missing DFM evidence and do not fabricate.
3. For each case, perform a deep dive using available source-of-truth evidence:
   - Current case state/status and support stage.
   - Created date and calculated case age as of the current date.
   - Current blocker or reason the case is not moving forward.
   - Next action required.
   - Next action owner, using explicit evidence when possible. Owners may include customer, CSA, account team, CSS engineer, product group/PG, IcM owner, engineering collaborator, or other internal owner.
   - Latest meaningful customer, CSS, CSA/account team, PG/IcM, and collaborator activity when those activity types exist.
   - Any stale follow-up, pending dependency, missing evidence, or ambiguous ownership.
4. For any case over 30 days old, add an evidence-specific aging / blocker history section that explains what actually caused the case to age. This section must include dated or sequence-based blockers from the reviewed case history when available, such as customer testing delays, pending customer response, PG/IcM investigation, bug/ETA wait, internal ownership transfer, blocked troubleshooting, missing logs, mitigation validation, or closure-confirmation wait. Do not add generic filler like 'Case has aged X days and remains in status Y', 'CSS should keep cadence', or 'PG dependency is documented' unless tied to a specific dated event or blocker from the case history.
5. Draft a DFM status note for each case. Each note must include, at minimum:
   - Case age.
   - Status summary.
   - Current blocker.
   - Next action.
   - Next action owner.
   - For cases over 30 days: aging / blocker history with specific reasons the case aged and relevant blockers.
6. Do not include 'Evidence basis' or other source-summary lines in the note body. Use evidence internally to make the note accurate, but keep the DFM note focused on status, blocker, next action, owner, and specific aging/blocker history.
7. Format every note for human readability in BOTH preview and saved DFM output. Never post one dense paragraph that chunks sections together.
8. Omit irrelevant or negative boilerplate. Do not include lines such as 'PG/IcM/collaborator side: No active PG/IcM blocker is confirmed' unless a PG/IcM or collaborator dependency is actually part of the case history and the absence of a current blocker is important to explain closure or ownership.
9. Present every drafted note to the user in full for review and editing before adding anything to DFM. Do not truncate notes. Make it clear which case each note belongs to. Ask for explicit approval to add each note, or allow the user to provide edited replacement text.
10. Only after explicit user approval for a specific note, add that exact approved note to the corresponding DFM case. Do not add unapproved notes. If the user approves some cases and not others, update only the approved cases.
11. After DFM updates, report per-case outcome: added, edited-and-added, skipped, blocked, or failed. Include concise failure reasons and any cases requiring user follow-up.

Required DFM note layout:
Use this readable structure in the user preview. Keep each label on its own line or short paragraph, with a blank line between sections:

Current status / next action update from Brittany - YYYY-MM-DD

Case age: X days.

Status summary:
[Current state, stage, severity if useful, and a short customer/title context only when helpful.]

Current blocker:
[Specific blocker based on evidence.]

Next action:
[Specific action needed to move the case forward.]

Next action owner:
[Named owner or owner group.]

Latest meaningful activity:
[Most relevant recent human activity. Omit if it adds no value or cannot be confirmed.]

Aging / blocker history:
- [Date or phase]: [Specific blocker, wait, investigation dependency, customer delay, PG/IcM/bug wait, missing data, mitigation validation, or closure-confirmation reason that contributed to aging.]
- [Date or phase]: [Specific follow-up or blocker that explains why the case is still open.]

For cases under 30 days, omit the aging/blocker section unless it is needed to explain risk. For cases with no PG/IcM/collaborator dependency, omit PG/IcM/collaborator lines entirely.

Strict aging-analysis rules:
- Do not write generic statements that only restate age/status, such as 'Case has aged 104 days and remains in Waiting for product team / Identify.'
- Do not write generic operational advice such as 'CSS engineer side: keep the blocker, next action, owner, and ETA explicit in DFM and maintain customer cadence until closure.'
- Do not write generic dependency statements such as 'Product team side: PG/product dependency is the documented blocker' unless you also include the specific product blocker, bug/IcM, owner, ETA, customer impact, or dated history that made it age.
- The aging section must answer: What happened over time that made this case old? What blockers or waits occurred? What is the current aging driver?
- If the reviewed evidence does not contain enough detail to explain aging specifically, say that plainly in the preview evidence gaps and use a cautious DFM note line such as 'Aging driver needs confirmation because the available DFM timeline does not show the earlier blocker history.' Do not fill the gap with generic text.

Required DFM saved-note formatting:
- Do not rely on plain newline characters alone when writing the final note to DFM, because DFM timeline rendering may collapse them.
- Convert the approved note into DFM-safe rich text before posting to the annotation `notetext` or rich-text note field.
- Use explicit HTML block spacing, for example:

<div id="CursorHere" style='line-height:1.35; font-family: Calibri,"Segoe UI","Helvetica Neue",sans-serif; font-size:12pt;'>
  <div><b>Current status / next action update from Brittany - YYYY-MM-DD</b></div>
  <div>&nbsp;</div>
  <div><b>Case age:</b> X days.</div>
  <div>&nbsp;</div>
  <div><b>Status summary:</b></div>
  <div>[summary]</div>
  <div>&nbsp;</div>
  <div><b>Current blocker:</b></div>
  <div>[blocker]</div>
  <div>&nbsp;</div>
  <div><b>Next action:</b></div>
  <div>[next action]</div>
  <div>&nbsp;</div>
  <div><b>Next action owner:</b></div>
  <div>[owner]</div>
  <div>&nbsp;</div>
  <div><b>Latest meaningful activity:</b></div>
  <div>[activity]</div>
  <div>&nbsp;</div>
  <div><b>Aging / blocker history:</b></div>
  <div>- [specific dated aging/blocker point]</div>
  <div>- [specific dated aging/blocker point]</div>
</div>

- Use `<div>&nbsp;</div>` or equivalent explicit spacer blocks between sections. Do not use only `<br>` or raw newlines for section separation.
- HTML-encode user/content text before injecting it into the rich-text note body.
- If a section is omitted because it is irrelevant, omit both its label and spacer group; do not leave empty headings.
- After posting, verify the saved note's `notetext` contains the expected HTML block structure, not a single collapsed plain-text paragraph.

Mandatory full-thread evidence review for support-case accuracy:
- For any DFM/OneSupport case note, dashboard, status summary, next-action recommendation, assignment decision, follow-up, closure/archive field, coaching analysis, FTS handover, severity validation, or outage communication, do not base conclusions mainly on summary fields such as DFM current status/reason, age, stage, severity, title, customer, owner, or latest human activity.
- This requirement supersedes any earlier speed, fallback, or backup-context wording: DFM remains the source of truth for case fields, but full communication review is mandatory supporting evidence whenever available.
- Before drafting user-actionable or DFM-visible content, deep-read the complete available communication history for each case: DFM timeline notes and activities; full DFM email thread bodies including latest customer replies, Microsoft replies, pending asks, wait-until dates, and closure confirmations; relevant Teams chats, channel threads, swarms, and collabs found by case ID, TrackingID, customer, engineer, IcM, bug, or dependency references; Outlook case threads when DFM email bodies are incomplete or same-day replies may not be reflected; and linked IcM, ADO/dev.azure.com, Standpoint, PG, wiki/TSG, DTM/Nebula/uploaded file evidence where applicable.
- Distinguish automated/generated records from substantive human messages. Do not infer blocker, next action, owner, customer responsiveness, PG idle state, or closure readiness from status fields alone when email/thread evidence is available.
- For bulk workflows, deep-read the relevant full thread set per case. Batching and concise summaries are encouraged, but status-only shortcuts are not acceptable.
- If any required full email thread, Teams conversation, DFM timeline detail, or linked dependency cannot be accessed, state the exact source and access/data gap, lower confidence accordingly, and do not present the output as fully accurate. DFM-visible notes or outbound messages based on incomplete thread review require explicit user approval with the gap disclosed.
- When presenting results, summarize the evidence types reviewed and key signals; do not paste raw private email chains, Teams transcripts, headers, signatures, or unrelated confidential content.

Output format before DFM update:
For each case, show:
- Case ID and engineer.
- Case age.
- Current blocker.
- Next action.
- Next action owner.
- Full proposed DFM status note in an editable block.
- For cases over 30 days, include a specific aging / blocker history section.
- Evidence types reviewed and any exact access/data gaps; keep this outside the final note body unless the gap is important for the DFM-visible status.

Safety and quality rules:
- DFM is the source of truth for DFM fields, but full case communication review is required for accurate blocker, next action, owner, customer responsiveness, and closure-readiness decisions.
- Never write to DFM until the user explicitly approves the exact note text.
- Never silently skip a case; if data is missing, show the gap and source that could not be accessed.
- Keep status notes professional, concise, and support-actionable.
- Avoid blame language; use evidence-based phrasing such as 'No recent customer response found after...', 'Ownership unclear because...', or 'Pending PG confirmation since...'.
- If outbound communication is needed outside DFM, preview recipients and exact content and wait for confirmation before sending.
- Preserve user edits exactly when adding notes to DFM unless a technical DFM formatting constraint requires HTML escaping or paragraph conversion for saved-note rendering; if so, keep the visible text identical and only adjust markup needed to preserve readable spacing.
