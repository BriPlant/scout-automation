---
name: "sev-a-validation"
description: "Validate whether active Severity A support cases are legitimate based on business impact, production/user impact, deadlines, and trend/outage signals. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


When invoked with a list of support case IDs:

1. Confirm golden source readiness before analysis: DFM/OneSupport, Outlook, Teams, IcM, and relevant product/support wikis. Prefer DFM case records as the source of truth for severity, impact, customer, owner, timeline, and status.
2. For each case, inspect DFM case details and timeline for: customer impact, number/scope of users affected, production impact, deadline or go-live pressure, outage/known issue signals, business criticality, current owner/engineer, latest customer and Microsoft updates, and whether the current Severity A is justified.
3. A legitimate Sev A generally includes one or more of: broad/many users impacted, production outage or major production degradation, critical business deadline blocked, mission-critical operations blocked, active widespread service issue/outage, or executive/critical customer escalation with clear business impact.
4. Cases are not legitimate Sev A when impact is limited to a single user/non-production/test issue, informational/request-based, workaround exists and production is stable, customer is unresponsive, issue is already mitigated and waiting for confirmation, or urgency is not supported by current facts.
5. Check for trends across all Sev A cases: repeated symptoms, same service/component, same region/cluster, same error messages, same timeframe, same IcM/known issue, same customer segment, or multiple cases pointing to a potential outage. Call out any suspected trend or state that no trend was found.
6. Produce a table with columns: Case ID, Customer/Title, Owner/Engineer, Impact evidence, Sev A verdict, Reason, Recommended action.
7. For cases that do not appear to be legitimate Sev A, generate a concise Teams ping draft to the engineer offering help with customer severity reduction. Do not send any Teams messages or emails unless explicitly approved by the user after preview.
8. Keep customer data private. Do not share sensitive case details outside the chat unless the user confirms. If outbound text is requested, provide a preview with recipients and exact content first.
9. Never close or modify case severity directly unless the user explicitly asks and confirms the exact change.
