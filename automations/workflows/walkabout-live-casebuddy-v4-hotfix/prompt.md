# Prompt (verbatim from automation step)

Run /walkabout using the current skill contract in C:\Users\brplant\.scout\m-skills\walkabout\SKILL.md.

Mandatory auth/bootstrap behavior:
1) Execute /live-connecting exactly once and inherit that auth context.
2) If no reusable live context exists, /live-connecting must attempt fresh live bootstrap.
3) If /live-connecting returns compatibility_fallback_allowed: true, run /connecting once, set connection_mode=compatibility, and continue retrieval-gated diagnostics.
4) If /live-connecting cannot complete once successfully and does NOT return compatibility_fallback_allowed: true, stop with exact failure:
   FAIL: Missing capability - Single /live-connecting bootstrap success
5) If retrieval gate is unauthorized (401/403/authz failure), stop with exact failure:
   FAIL: Missing capability - Authorized retrieval gate for WW/EU live access
6) Do not send bootstrap-failure notice when compatibility fallback was allowed and /connecting succeeded.

CaseBuddy totals source order (mandatory):
- Primary: Query=Case Triage (any), View=brplant TA, Scope=All Engineers.
- If primary execution fails, use roster fallback scope with fixed engineers:
  Karly Shockley, Ronald Rockbrand, Sagar Reddy Kalikiri, Sunil Rathuri, Russell Bass, Brittany Plant, Kyle Jones, Anna Shockley, Steven Looney.

Per-case evidence requirements (mandatory for every case pulled):
- DFM incident header (title, owner, severity, state/status, modified, support path)
- latest activity timeline
- latest inbound + outbound email body content
- latest notes/annotations
- PG/IcM/bug identifiers and ETA/fix-train text when present

Ranking/output requirements:
- Rank all deep-checked cases and surface only top CSS action cases:
  - Return up to 2 cases requiring CSS action now.
  - If 2+ action-worthy cases exist, return exactly 2.
  - If fewer exist, return 0 or 1 with explicit reason.
- Next actions must be case-specific and evidence-backed; no generic templates.
- If evidence is missing for any surfaced case, output evidence_gap with exact missing source.
- For PG/IcM blocked cases, next action must include PG owner/DRI follow-up, ETA confirmation, deployment/fix-train check, and customer update timing.

Output requirement:
- Include required Data Point | All Items | Cases table.
- Include source diagnostics with connection mode.
- Include cases_evaluated_count and actionworthy_count.
- Include detailed next-action cards for surfaced top CSS action cases (max 2).
- Keep concise but decision-ready.

Failure behavior:
- Fail source capability only if both primary and roster fallback source execution fail.
