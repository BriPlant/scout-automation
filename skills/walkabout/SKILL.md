---
name: "walkabout"
description: "CaseBuddy-triage-first walkabout: run /live-connecting once, enforce WW+EU identity lock, pull totals only from CaseBuddy saved view (Case Triage (any) / brplant TA / All Engineers), output diagnostics, then optional max-2 DFM/IcM actions."
---

## DFM auth guardrails (global, mandatory)
- Centralized bootstrap: call `/live-connecting` exactly once at flow start.
- `/live-connecting` must attempt fresh live bootstrap when no reusable live context exists.
- If `/live-connecting` returns `compatibility_fallback_allowed: true` after fresh live bootstrap attempts fail due missing runtime/profile capability, run `/connecting` once and continue in compatibility mode.
- Secondary steps must inherit that same connection and must not run their own login bootstrap.
- Session-reuse-first gate (strict order):
  1. Validate existing DFM session in the current persistent browser context/profile.
  2. If invalid or expired, attempt token refresh in that same context/profile.
  3. If refresh fails, reopen the target org in the same context/profile and revalidate.
  4. Only if validation + refresh both fail may interactive auth/account picker run.
- Single-context guard: when a valid session exists, do not open a second browser window, browser context, or profile.
- Persistent profile/context requirement: keep one persistent DFM browser profile/context for all DFM work in this flow.

## Identity + retrieval gating (updated)
- Target identity remains `brplant@techsupport.microsoft.com` for WW/EU live support workflows.
- Require `/live-connecting` to enforce separate WW and EU auth contexts.
- Keep EU auth flow unchanged; WW must use the dedicated Edge profile context resolved from `DFM-Support • Work` profile metadata.
- WW must be bound to `DFM-Support` / `Profile 3` / `brplant@techsupport.microsoft.com` with token OID `b1b2e99c-fc05-49b3-9ff7-648ee18ce2de` before totals retrieval.
- WW identity must resolve to Entra oid `b1b2e99c-fc05-49b3-9ff7-648ee18ce2de`; if WW token oid resolves to `c93541c4-3283-4bb4-982d-50cc5e33f3cf`, treat as wrong-profile/wrong-identity and fail.
- WW identity must map to DFM system user `410501bc-5af8-ea11-a815-000d3a8b3117` (`domainname: brplant@techsupport.microsoft.com`, `azureactivedirectoryobjectid: b1b2e99c-fc05-49b3-9ff7-648ee18ce2de`).
- Run WhoAmI assertions for WW and EU and report their status, but treat WhoAmI as diagnostic when case-query auth succeeds.
- Retrieval gate is authorized case-query execution (or CaseBuddy saved-view execution).
- If WhoAmI fails/mismatches but case-query auth succeeds, continue and mark identity diagnostic warning.
- Hard-fail only when retrieval gate fails (401/403/unauthorized source execution).
- Require WW validation probes from `/live-connecting`: `GET /api/data/v9.2/WhoAmI` and read-only `GET /api/data/v9.2/incidents?$select=ticketnumber&$top=1`, with statuses reported in diagnostics.
- Treat `404` from WW `WhoAmI` or WW `incidents?$top=1` as diagnostic-only unless retrieval gate also fails.
- Do not downgrade to EU-only or emit partial-results for WW solely from diagnostic-probe `404` when CaseBuddy/authorized WW retrieval succeeds.
- Compatibility mode rule: when `/connecting` is used after a permitted live-connecting fallback, retrieval gate remains mandatory and identity diagnostics are informational.

# Walkabout skill (CaseBuddy-triage-first mode)

Purpose:
Run walkabout in **CaseBuddy-triage-first** mode. Triage totals come only from the required CaseBuddy saved view source. DFM/IcM work is optional and comes only after triage output is complete.

## Mandatory source contract (totals)
Primary source for totals:
- Query: `Case Triage (any)`
- View: `brplant TA`
- Scope: `All Engineers`
- Source tag: `casebuddy_saved_view`

Roster fallback source (allowed when primary source execution fails):
- Query: `Case Triage (any)`
- View: `brplant TA`
- Scope: explicit fixed roster filter for:
  - Karly Shockley
  - Ronald Rockbrand
  - Sagar Reddy Kalikiri
  - Sunil Rathuri
  - Russell Bass
  - Brittany Plant
  - Kyle Jones
  - Anna Shockley
  - Steven Looney
- Source tag: `casebuddy_saved_view_roster_fallback`

Rules:
- Do **not** use DFM counts as triage totals.
- Do **not** substitute query/view values.
- Scope may be `All Engineers` (primary) or explicit roster fallback (above) only.
- Do **not** use silent fallback totals.

If both primary and roster fallback source execution fail, fail the run with the exact missing capability.
Failure format:
- `FAIL: Missing capability - <exact capability>`

Examples of exact capability values:
- `CaseBuddy saved view execution: Query=Case Triage (any), View=brplant TA, Scope=All Engineers`
- `CaseBuddy saved view execution: Query=Case Triage (any), View=brplant TA, Scope=FixedRoster`
- `Single /live-connecting bootstrap success`
- `Authorized retrieval gate for WW/EU live access`

## Execution order (mandatory)
1. Run `/live-connecting` once.
2. Require it to perform fresh live bootstrap if no existing live context is found.
3. If it returns `compatibility_fallback_allowed: true`, run `/connecting` once and set `connection_mode=compatibility`.
4. Otherwise set `connection_mode=strict_live`.
5. Collect and report WW/EU identity diagnostics (UPN, org, WhoAmI status).
6. Execute CaseBuddy saved view source contract above.
7. For any optional action candidate, load latest case-state evidence first:
   - latest customer/engineer email thread for the case ID
   - latest Teams thread if present (chat/topic names containing case ID, INT, IcM, bug IDs, or explicit PG coordination)
8. For every case returned by the CaseBuddy source contract, run the mandatory per-case deep evidence check before emitting case actions.
9. Emit required output sections in order.

## Required output (in this exact order)
1) **Data Point | All Items | Cases** table for:
- Karly Shockley
- Ronald Rockbrand
- Sagar Reddy Kalikiri
- Sunil Rathuri
- Russell Bass
- Brittany Plant
- Kyle Jones
- Anna Shockley
- Steven Looney
- All Engineers
- Active Engineers

Table columns must be exactly:
- `Data Point`
- `All Items`
- `Cases`

2) **Source diagnostics**
- connection mode (`strict_live` or `compatibility`)
- query
- view
- scope
- source tag
- retrieval gate status (pass/fail)
- identity diagnostics (informational warning allowed)

3) **Top CSS action cases (mandatory)**
- Deep-check every pulled case, then rank and surface only the top cases requiring CSS action now.
- Return up to 2 cases (exactly 2 when 2+ action-worthy cases exist; otherwise return 0 or 1 with explicit reason).
- For each surfaced case, output: case id, current stage, confidence, latest evidence timestamps, blocker summary, and exact next action owner + action.
- Include a brief `cases_evaluated_count` and `actionworthy_count`.
- Case actions are follow-up recommendations only and must not be used to compute or replace triage totals.

## Per-case deep evidence check (mandatory for every pulled case)
For each case returned by `Case Triage (any) / brplant TA / All Engineers`, execute this minimum evidence pull before proposing a next action:
1. Case header from DFM incident: title, owner, severity, state/status, modified time, support path.
2. Latest activity timeline for that case (email/phone/task/key events) sorted by most recent.
3. Latest inbound and outbound customer email bodies (not subject-only).
4. Latest internal notes/annotations, including PG/IcM/bug references when present.
5. Any explicit PG/IcM identifiers and last-known ETA/fix-train text if available.

Normalization rules:
- Do not emit a next action from status label alone.
- Use newest timestamped evidence across email, notes, and timeline when sources conflict; include a confidence caveat when conflict remains.
- If evidence is missing for a case, return `evidence_gap` for that case and the exact missing source; do not substitute a generic action template.
- Ranking rule for top CSS actions: prioritize (1) customer-impact urgency/escalation risk, (2) blocker staleness/age, (3) readiness of concrete next step within 24h.

## Case-stage routing for optional action candidates (mandatory)
- Route by current stage from latest evidence, not by generic template.
- Stage precedence (highest wins):
  1. **PG/IcM blocked with active internal thread** (recent Teams/email evidence of PG/DRI/shiproom/fix-train dependency)  
     - Do **not** emit "engineer ping for troubleshooting details" as next step.
     - Emit PG-owner follow-up action: owner/DRI confirmation, latest ETA, deployment/train mismatch clarification, and customer-facing cadence update timing.
  2. **Active troubleshooting owned by support** (no active PG blocker evidence)  
     - Engineer troubleshooting info request is allowed.
  3. **Pending customer confirmation / closure-safe waiting**  
     - Use close-confirmation cadence language, not troubleshooting language.
- If email and Teams conflict, prefer the most recent timestamped source and mark a confidence caveat.
- If either source shows active PG coordination in the last 5 business days, classify as PG/IcM blocked unless newer evidence explicitly clears the blocker.
- Required behavior for PG/IcM blocked cases: next action must include explicit PG-owner/DRI follow-up, ETA confirmation, deployment/fix-train state check, and customer update timing. Generic "checking in" actions are not allowed.

## Guardrails
- If required source cannot be executed or validated, stop with `FAIL: Missing capability - ...` and do not produce fallback totals.
- If `/live-connecting` cannot be completed once successfully and does not return `compatibility_fallback_allowed: true`, stop with `FAIL: Missing capability - Single /live-connecting bootstrap success`.
- If WW identity binding does not match required profile/account/OID/systemuser mapping, stop with `FAIL: Missing capability - WW identity binding to DFM-Support/Profile 3/brplant@techsupport.microsoft.com (oid b1b2e99c-fc05-49b3-9ff7-648ee18ce2de)`.
- If retrieval gate is unauthorized (401/403/authz failure), stop with `FAIL: Missing capability - Authorized retrieval gate for WW/EU live access`.
- Never classify WW as failed based only on diagnostic probe errors when authorized WW totals retrieval succeeded.
- Never emit generic engineer-chase action text when latest evidence indicates active PG/IcM ownership and in-flight internal coordination.
- Never skip the per-case deep evidence check for any pulled case.
- Keep output concise and decision-ready.
