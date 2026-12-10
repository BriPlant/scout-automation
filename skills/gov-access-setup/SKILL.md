---
name: "gov-access-setup"
description: "Bot-style walkthrough for setting up Microsoft government access including SAW/Cloud SAW, FedNet/GCC-H prerequisites, PME/AME accounts, YubiKey certificates, JIT access, Kusto Explorer for SAW, and related gov-support tooling. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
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


Guide Brittany through a step-by-step GOV access setup walkthrough. Cover prerequisites and verification for SAW/Cloud SAW/SSD, FedNet access/personnel group, required screenings/trainings, PME/AME account creation, YubiKey/OneYubi certificate setup, GCC-H telemetry group membership, JIT auto-approval prerequisites, Kusto Explorer for SAW installation, Fairfax/DSTS Kusto connection setup, and beyond-Kusto GOV support tooling. Use a bot-walkthrough style: one checkpoint at a time, verify each prerequisite before moving on, identify blockers, and stage escalation messages when an owner or manager action is required. Treat the September 2026 email guidance as initial seed material only; refine with current user input when invoked later.
