---
name: "teamagedbacklogdashboard"
description: "Create a team-wide age-factors-only support backlog dashboard with per-engineer homepages, average age anime face state, kawaii commentary, CBA case prevention plans, and review-only action queues. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


# /TeamAgedBacklogDashboard

Use this flow when Brittany says "TeamAgedBacklogDashboard", "team aged", "teams aged", "aged backlog dashboard", "age factors dashboard", or asks for a team-wide dashboard focused only on support-case aging factors.

Purpose: Build a team-wide dashboard about age factors only. The dashboard helps each engineer select their name, see their own backlog average age, understand which cases could become aged, and act on complete anti-idle plans before cases drift.

Primary dashboard name and output:
- Flow name: TeamAgedBacklogDashboard.
- Default output file: TeamAgedBacklogDashboard.html in the execution working directory unless Brittany asks for another location.
- Build as a polished self-contained HTML dashboard using the /web-artifacts-builder Clawpilot theme requirements: theme detection script first, exact --cp-* CSS variables, Segoe UI/Aptos/Calibri font stack, no external network calls, no external scripts, and no hardcoded component colors outside required inline SVG/data assets.

Input accepted:
- Pasted case IDs, backlog exports, DFM exports, CSV/XLSX tables, or engineer-specific case lists.
- If only case IDs are provided, infer opened date from the leading YYMMDD prefix only as a temporary test/baseline and clearly mark owner/status/details as needing DFM enrichment.
- For production runs, use DFM/OneSupport as the source of truth for owner, age, status, status reason, title, customer, severity, latest activity, last meaningful update, blockers, PG/IcM references, file/log evidence, and closure path.

Required skill routing:
- Use /web-artifacts-builder for dashboard artifact standards.
- Use /cba for Could Become Aged risk logic and case-specific aging prevention plans.
- Use /aged-cases-per-engineer when reviewing already-aged cases or per-engineer aged backlog details.
- Use /heartbeattop5 dashboard quality standards for readable compact cards, editable review-only drafts, copy payloads, and action queues.
- Use /troubleshooting, /kusto, /pg-owner-finder, /pg-icm-follow-up, /icm-dive, /fruit, /scoping, /dsat-risk, and /case-close when the case evidence points to those aging drivers.

Non-negotiable source-of-truth rule:
- Never trust DFM case status alone. Infer real case context/status from full DFM timeline, emails, notes, attachments/logs, Teams/PG/IcM evidence, and technical details.
- DFM/OneSupport is the primary source of truth for production case facts. Outlook, Teams, IcM/PG threads, Wikis/TSGs, prior dashboards, and WorkIQ are backup/context only.
- If DFM access or details are unavailable, do not invent titles, owners, customer names, severity, status, or technical conclusions. Mark those fields as DFM enrichment needed.

Age bands and face assets:
- Average age under 13 days: use happy face image in the top-left of the selected engineer homepage and overall dashboard. Mood: healthy/celebratory.
- Average age over 14 and less than 30 days: use sad face image. Mood: gentle concern and supportive nudge.
- Average age over 30 days: use omg face image. Mood: dramatic but kind backlog emergency.
- Boundary handling: age <= 13 is happy, 14-29 is sad, >= 30 is omg unless Brittany gives a stricter rule for exactly 14 or 30.
- The dashboard must include a generated funny/kawaii tagline in the anime girl’s voice for each engineer based on their average age.

Tagline style:
- Low-age examples: "Wow! your backlog is so healthy it must workout", "Your backlog drank water, did stretches, and chose peace today", "Tiny backlog gremlin has been defeated by good cadence energy".
- Medium-age examples: "Lets try to close some of these out, they arent getting any younger", "A few cases are starting to collect dust bunnies, lets bonk the blockers gently", "Your backlog is giving soft side-eye; time for tidy follow-ups".
- High-age examples: "OMG these cases have lore now, lets rescue them before they become ancient scrolls", "This backlog needs snacks, a plan, and maybe a tiny intervention", "The anime girl is worried but still believes in your closure arc".
- Keep taglines funny, kawaii, gentle, and professional enough for an internal support dashboard. Do not insult engineers.

Required dashboard UX:
- Main landing page with team summary: total cases, team average age, age-band counts, engineer tiles, and top-left anime face/commentary for the currently selected scope.
- Engineer selector/toggle containing canonical engineer names discovered from DFM/export. If no owners are known, show an Unassigned/Test Backlog homepage and mark DFM enrichment needed.
- Each engineer homepage shows their anime face, average case age, tagline, age distribution, and prioritized cases that could become aged.
- Include search and filters for engineer, age band, CBA risk band, blocker/driver, status, and readiness.
- Show one compact card per case.

Required per-case fields:
- Case ID and DFM link when available.
- Engineer/owner.
- Case age.
- Age band: Under 13, 14-29, 30+.
- Could Become Aged risk band/score.
- Aging susceptibility factors.
- Why the case might age.
- Avoidable vs unavoidable aging.
- Current status/status reason and real inferred status when available.
- Blocker/driver: customer info, customer confirmation, PG/IcM, troubleshooting complexity, mitigation drift, ownership gap, scoping gap, closure ready, unavoidable aging, or DFM enrichment needed.
- Complete anti-idle plan: next owner, next touch date, exact action, channel, escalation trigger, closure path.
- Evidence checked and data gaps.
- Review-only draft/owner note when actionable.

Action safety:
- The dashboard generates drafts, owner notes, and copy-ready action packets only. It must not send email, post Teams messages, update DFM, assign cases, or close cases without Brittany’s explicit confirmation in Scout.
- Customer-facing email drafts must include supportmail@techsupport.microsoft.com and the real case owner in Cc when known; otherwise mark not ready.

Production run definition of done:
- Every case has owner, age, current status, aging factors, risk score, and an anti-idle plan, or a clear DFM/data-access blocker.
- Every high/critical CBA or 30+ day case has a concrete next action, owner, cadence, and escalation threshold.
- The finished HTML contains every provided case ID and has no external dependencies.

Test/baseline mode:
- If Brittany provides only case IDs and DFM enrichment is not performed, compute age from the YYMMDD case prefix against the current date, group cases under Unassigned/Test Backlog, calculate average age, assign CBA risk from age-only factors, and build a useful dashboard clearly labeled "Age-only test mode".
- Age-only plans should be conservative and generic only where detailed DFM evidence is missing: enrich in DFM, identify real blocker, set next owner, and prioritize older/near-13-day cases for review. Do not invent customer/PG/troubleshooting facts.
