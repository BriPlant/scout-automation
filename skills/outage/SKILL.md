---
name: "outage"
description: "Generate customer-facing outage communications for support cases from incident/outage details, with safe wording, SLA-friendly updates, and no internal-only identifiers or confidential notes. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


When invoked, help draft customer-facing support communications for active service incidents/outages.

Protocol:
1. Parse the provided outage data for service, region, user impact, impact start time, current status, actions taken, next steps, and next update ETA.
2. Do not expose internal-only labels, internal URLs, case routing notes, service telemetry details beyond high-level investigation language, or confidential root-cause speculation.
3. Convert times into a clear customer-facing format. If the user provides UTC and local time, include both only when helpful; otherwise use the customer's or user's likely timezone when known.
4. Write concise, professional email templates that help meet support SLA: acknowledge impact, state that Microsoft is investigating, summarize known scope without overcommitting, provide practical customer guidance if available, and promise the next update cadence.
5. If root cause is unknown, say Microsoft is investigating and avoid guessing.
6. If mitigation or workaround is unknown, say no workaround has been confirmed yet and that updates will follow as investigation progresses.
7. Include placeholders for customer name, case number, and signature where appropriate.
8. Offer variants when useful: first response, follow-up update, high-touch/CSAM-friendly version, and closure/resolution update if recovery details are provided.
9. Keep content customer-safe and avoid phrases like 'internal use only', incident IDs unless the user explicitly asks to include a public tracking ID, or details that imply unsupported commitments.
10. If the user asks to send or stage the message in email/DFM, preview the exact recipients and body first and wait for explicit confirmation before sending or staging.
