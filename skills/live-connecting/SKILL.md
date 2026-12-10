---
name: "live-connecting"
description: "Run strict live DFM authentication for CaseBuddy/Walkabout/Heartbeat Top 5 with separate WW/EU auth contexts, preserving EU flow and binding WW to the dedicated DFM-Support Edge profile."
---

# Live Connecting skill

Use this skill for live case-data workflows that require strict identity diagnostics across EUDFM and WWDFM (CaseBuddy, Walkabout, Heartbeat Top 5, and similar automations).

## Goal
Deliver reliable live case retrieval while preserving authentication and authorization boundaries. Do not make WhoAmI a hard prerequisite for every retrieval.

## Protocol separation (mandatory)
- `live-connecting` is independent from `connecting`.
- Do not call `/connecting`.
- Do not inherit `/connecting` account-fallback logic.
- Do not switch to or retry with `brplant@microsoft.com` in this skill.

## Walkabout compatibility fallback (targeted)
- Default mode remains strict and independent.
- Before signaling compatibility fallback, this skill must attempt a fresh live bootstrap in this order:
  1. attach existing authorized WW/EU contexts
  2. launch new persistent WW/EU contexts using the required profile binding
  3. perform interactive sign-in with `brplant@techsupport.microsoft.com` when prompted
- Only after all fresh live bootstrap attempts fail due missing runtime/profile capability may compatibility fallback be returned.
- For Walkabout recovery only, when strict bootstrap cannot be established because required WW profile/context binding capability is unavailable in the current runtime (not an auth denial), return a structured compatibility result:
  - `compatibility_fallback_allowed: true`
  - `fallback_reason: <exact missing runtime capability>`
  - `next_step: call /connecting and continue with retrieval-gated diagnostics`
- Do not auto-run `/connecting` inside this skill; only signal compatibility fallback to the caller.
- Compatibility fallback does not waive auth/authz boundaries. Retrieval still must pass authorized case-query execution.

## Required live identity (mandatory)
- Required identity for both EUDFM and WWDFM: `brplant@techsupport.microsoft.com`.
- If account picker appears, explicitly choose `brplant@techsupport.microsoft.com`.
- If that identity is unavailable or fails, stop and report exact blocker.
- No alternate-account fallback.

## WW/EU context separation (mandatory)
- Keep existing working EU DFM auth behavior unchanged.
- WW and EU must run in separate browser contexts; do not share token or cookie state between them.
- Never copy cookies/tokens between contexts or profiles.
- EU context: keep current persistent EU context/profile behavior.
- WW context: bind to the dedicated Edge profile display name `DFM-Support • Work` (signed in as `brplant@techsupport.microsoft.com`).
- Resolve the profile directory dynamically from Edge Local State `profile.info_cache`; do not assume the directory equals the display label.
- Current known mapping to verify each run:
  - profile display/shortcut: `DFM-Support`
  - profile directory: `Profile 3`
  - profile user: `brplant@techsupport.microsoft.com`
  - expected WW Entra oid: `b1b2e99c-fc05-49b3-9ff7-648ee18ce2de`

## WW profile binding and launch/attach mechanism
- Preferred: attach to an already-authorized Edge session using the resolved WW profile directory.
- Supported fallback: launch Edge/Playwright persistent context with:
  - user data dir: `%LOCALAPPDATA%\\Microsoft\\Edge\\User Data`
  - profile directory: resolved `Profile 3` (or dynamically discovered equivalent for `DFM-Support • Work`)
- If direct access to the Edge user-data/profile path is unavailable, stop and report the exact launch/profile configuration required; do not silently continue with another profile.

## Auth flow (standalone)
1. Discover and assert WW profile-directory mapping from Local State.
2. Reuse existing authorized EU context and existing authorized WW context first.
3. Validate active session on EU and WW hosts independently.
4. If either is invalid/expired, refresh that org in its own context/profile only.
5. If refresh fails, reopen that org in the same context/profile and revalidate.
6. Only then allow interactive sign-in/account picker for that org, selecting `brplant@techsupport.microsoft.com`.
7. Never substitute EU tokens/identities into WW or WW into EU.

## Edge profile binding (mandatory)
- Verify WW browser context is the support profile (`DFM-Support • Work`) with managed account `brplant@techsupport.microsoft.com`.
- Treat profile identity and account identity as separate checks; both must be correct.
- If profile context is wrong, do not continue to case pull.
- WW execution binding is strict and mandatory for run continuation:
  - profile display/shortcut must be `DFM-Support`
  - profile directory must be `Profile 3` (or dynamically resolved equivalent for `DFM-Support • Work` that resolves to the same account identity)
  - managed account/UPN must be `brplant@techsupport.microsoft.com`
  - token `oid` must be `b1b2e99c-fc05-49b3-9ff7-648ee18ce2de`

## Retrieval gating model
- **Primary gate:** successful authorized DFM/CaseBuddy query execution.
- **Diagnostic gate:** WhoAmI/system-user mapping checks.

### Required interpretation
- If case queries/saved-view execution are authorized, connection is usable for live retrieval.
- If WhoAmI fails but case queries succeed, continue and report WhoAmI as diagnostic warning.
- If case queries fail with auth/authz errors (401/403/0x80041d28), block retrieval and report as WW/EU authorization failure.
- `404` on WW `WhoAmI` or WW `incidents?$top=1` is diagnostic-only unless accompanied by primary-gate auth/authz failure.
- Do not mark WW as failed from diagnostic-probe `404` alone when primary-gate retrieval succeeds.

## Mandatory WW validation flow
1. Bootstrap separated EU and WW contexts.
2. On WW context, decode active auth token claims and capture `tid`, `oid`, `upn` (or equivalent identity claims).
3. Verify WW token `oid` is `b1b2e99c-fc05-49b3-9ff7-648ee18ce2de`; explicitly report if it equals prior failing `c93541c4-3283-4bb4-982d-50cc5e33f3cf`.
4. Call WW `GET /api/data/v9.2/WhoAmI` and capture `UserId`, `BusinessUnitId`, `OrganizationId`.
5. Confirm WW `WhoAmI.UserId = 410501bc-5af8-ea11-a815-000d3a8b3117`.
6. Call WW read-only probe: `GET /api/data/v9.2/incidents?$select=ticketnumber&$top=1`.
7. Validate the WW system user record with:
   - `GET /api/data/v9.2/systemusers(410501bc-5af8-ea11-a815-000d3a8b3117)?$select=systemuserid,fullname,domainname,azureactivedirectoryobjectid`
   - require `domainname = brplant@techsupport.microsoft.com`
   - require `azureactivedirectoryobjectid = b1b2e99c-fc05-49b3-9ff7-648ee18ce2de`
8. Run equivalent identity capture for EU (`tid`, `oid`, `upn`) for comparison only; do not alter EU auth flow.
9. Retrieve live case data after identity binding + auth/authz checks pass.

## Failure classification (mandatory)
- **WW identity hard-fail:** WW profile/account/token/systemuser binding mismatch (wrong profile, wrong UPN, wrong OID, wrong systemuser mapping), regardless of retrieval status.
- **WW hard-fail:** only when WW primary gate fails (authorized case query cannot execute, including 401/403/0x80041d28).
- **WW diagnostic warning:** token/WhoAmI/incidents probe anomalies that do not block authorized case query execution.
- Do not emit `partial-results warning` for WW when WW primary gate passed, even if diagnostic probes returned `404`.
- `404` probe anomalies remain diagnostic-only only after WW identity binding has already passed.

## Hard guardrails
- Preserve security boundaries.
- Do not bypass authentication or authorization.
- Do not create new identities.
- Do not reuse token material across orgs.

## Required output
Always report:
- authentication mechanism used per org (`attached-existing-session` vs `launched-persistent-profile`)
- resolved WW profile display name and selected profile directory
- exact UPN used for EUDFM
- exact UPN used for WWDFM
- whether UPNs match
- EU token claims: `tid`, `oid`
- WW token claims: `tid`, `oid`
- whether WW `oid` matches expected `b1b2e99c-fc05-49b3-9ff7-648ee18ce2de`
- WhoAmI status per org (diagnostic)
- WW WhoAmI payload IDs: `UserId`, `BusinessUnitId`, `OrganizationId`
- case-query authorization status per org (retrieval gate)
- WW incidents probe result (`/incidents?$select=ticketnumber&$top=1`) with HTTP status
- fresh EU/WW/combined case counts (when retrieval succeeds)
- per-engineer case counts with case IDs/names when available
