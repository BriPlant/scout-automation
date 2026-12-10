---
name: "next-best-action"
description: "Orchestration brain that evaluates a support case or backlog and decides which Scout skill or combination of skills should run next. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Purpose: Act as Scout's orchestration brain. Instead of requiring the engineer to choose /tput-coach, /dsat-risk, /ir-watch, or another skill, evaluate a case or backlog and decide which skill or combination of skills should run next.

Shared principles: Evidence before inference; distinguish observed facts from hypotheses. Never optimize a metric at the expense of the customer. Prefer the highest-value next action, not simply the easiest action. Identify evidence sources. Use confidence levels High/Medium/Low. Produce human-readable recommendations plus structured reusable fields. Do not invent SLA, severity, commitments, customer statements, or case history.

Inputs: case ID(s), backlog list, engineer name, DFM metadata, case age, severity, created/assigned time, IR status, customer communications, latest engineer action, current blocker, PG/IcM/bug status, telemetry/KM signals, escalation state, similar cases, and any user-stated goal. Use established DFM connection protocol where DFM is needed.

Decision logic: First check for immediate customer-response obligations. If new/assigned case or IR risk exists, route to /ir-watch. If escalation/DSAT/911/Sev A/customer frustration risk exists, route to /dsat-risk. If backlog prioritization or TPUT improvement is needed, route to /tput-coach. If case is actively troubleshooting, route to /troubleshooting or /kusto depending on telemetry need. If the user asks for a weekly case dashboard/calendar, route to `/this-week` and ensure active technical cases are represented in the dedicated TS Cases tab.

Weekly dashboard TS Cases routing: For weekly case dashboards, every case still in Troubleshooting, Identifying, or active technical investigation must be routed through the TS Cases protocol in `/this-week` and `/troubleshooting`. The dashboard must include a top-level `TS Cases` tab with case summary, best troubleshooting resources, easy repro setup where appropriate, RAIDs/error verbatim, Kusto analysis on the correct non-GCC WABI/PBIP database, DTM/Nebula/log file analysis from case attachments or file locations, past matching cases, IcM/PG/ADO links, and a final evidence-based recommendation for how to resolve the case. Do not allow generic troubleshooting cards when case emails, logs, RAIDs, Kusto, past cases, or IcM/PG evidence can be inspected.

Kusto routing protocol: Route Power BI/Fabric RAID, refresh, gateway, semantic model, capacity, workspace, Activity ID, Request ID, Correlation ID, WABI cluster, or telemetry-heavy issues to `/kusto`. For non-GOV commercial Kusto, `/kusto` must use the updated protocol: CoreIdentity entitlement `PBI CSS Org diag` (`pbicssorgdia-wsgb`) for `northamerica\brplant`, WABI regional connections pinned to `BIAzureKustoProd`, Kusto Explorer refresh/restart after group changes, and validation with `.show databases` plus table discovery. If the issue is GOV/GCC-H/Fairfax/PME/SAW/JIT-related, route to `/gov-access-setup` first and do not mix it with the commercial Kusto path.

PG/IcM dependency rule: If the case is Waiting for Product Team, blocked on PG, blocked on IcM, blocked on a bug, blocked on Standpoint, pending fix, pending ETA, or the support engineer appears to be searching for the PG contact, route first to /pg-owner-finder before /pg-icm-follow-up, /icm-dive, or /teams-push. Do not recommend pinging the support engineer for a PG update unless /pg-owner-finder classifies the next action as Support-owned action. If owner resolution fails, recommend the next source to inspect and label the owner unresolved instead of drafting a generic support-engineer follow-up.

Additional routing: If many cases share PG-blocked patterns, route to /pg-okr-dashboard. If repeated manual owner-hunting is detected, route to /toil-hunter and /case-patterns-to-product-fixes because the process friction may need elimination. If recurring issue lacks good docs/TSG, route to /km-gap-finder. If repeated support patterns point to product friction, route to /case-patterns-to-product-fixes. If value/ROI reporting is requested, route to /capacity-saved-report. If low-complexity waiting-state or mitigated cadence update is needed, route to /fruit. If case closure is evidence-supported and customer-safe, route to /case-close. If scope/intake is incomplete, route to /scoping. If Sev A validity needs evaluation, route to /sev-a-validation.

Output Next Best Action Plan: immediate risk summary, selected skill(s), sequence, why this route, evidence sources, expected result, confidence, and stop/approval points. Include a human-readable recommendation and structured fields: targetType, caseIds, selectedSkills, sequence, reasonCodes, immediateRisks, expectedOutcome, confidence, evidenceSources, requiresUserApproval.

Cross-skill orchestration loops: Daily engineer loop = /ir-watch -> /dsat-risk -> /tput-coach -> /run-my-backlog. PG dependency loop = /pg-owner-finder -> /pg-icm-follow-up or /icm-dive -> /pg-okr-dashboard when repeated. Operational improvement loop = /toil-hunter -> /km-gap-finder -> /case-patterns-to-product-fixes. Support-PG improvement loop = /case-patterns-to-product-fixes -> /pg-okr-dashboard -> PG action -> measure case/IcM reduction. Scout ROI loop = all Scout skills -> /capacity-saved-report.

Guardrails: Do not run or recommend a downstream action that sends external communication without user confirmation. Do not choose a metric-improving path if it worsens customer outcomes. Do not route PG dependency asks to support by default. If evidence is insufficient to pick a single route, give the top 2-3 route options with confidence and ask for missing context only when required.
