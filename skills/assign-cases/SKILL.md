# Assign Cases

## One-line summary
Reassign approved DFM cases to designated backup engineers using an OOF handoff plan with strict validation and auditability.

## Full description
Use this skill to execute planned OOF reassignments safely and consistently. It validates each case and target owner, applies hold/exception rules, performs assignment updates in DFM, and reports a per-case outcome with evidence. The goal is to preserve case momentum without routing mistakes or ownership violations.

This skill is intended for operational execution after routing decisions are already approved (for example from `/oof-assign` or a TA-approved handoff list).

## When to use
- You already have an approved mapping of `case -> backup owner`.
- Engineers are OOF and assignments must be moved quickly.
- You need a clean ledger of completed, held, and blocked reassignments.

## Required inputs
- Case list (ticket numbers).
- Target owner per case (UPN/display name resolvable in DFM).
- Any explicit exception rules (for example: hold Brittany-owned cases until EOD).
- Optional reason/context per reassignment (for audit notes).

## Guardrails (non-negotiable)
- Never assign without an explicit approved target owner for that case.
- Never infer owner identity from partial names when multiple matches exist.
- Never overwrite a case that is locked by policy, escalation, or ownership exception.
- Never mark a case complete if assignment save/verification did not succeed.
- Never perform bulk blind updates; each case requires individual verification.

## Processing flow
1. **Normalize input**  
   Parse case IDs, deduplicate, and normalize target owner identifiers.

2. **Resolve owners**  
   Resolve each target owner to a single valid DFM user identity.  
   If ambiguous or unresolved, mark case `blocked` and skip reassignment.

3. **Pre-check each case**  
   Validate case exists, is accessible, and is eligible for reassignment.  
   Capture current owner and relevant status metadata before changes.

4. **Apply exception rules**  
   Evaluate holds/skip conditions (e.g., protected owners, explicit do-not-move, EOD hold list).  
   Cases matching exception rules are marked `held` with reason.

5. **Execute reassignment**  
   Update owner in DFM for eligible cases only.

6. **Post-save verification**  
   Re-read each changed case and verify owner now equals intended target.  
   If mismatch or save failure, mark `blocked` and capture exact failure.

7. **Emit final ledger**  
   Return per-case outcomes as `assigned | held | blocked` with reason and evidence.

## Output contract
For every case, include:
- `case_id`
- `requested_target_owner`
- `pre_owner`
- `final_owner` (if changed)
- `result` (`assigned`, `held`, or `blocked`)
- `reason` (mandatory for held/blocked)
- `timestamp`

Also include a summary:
- total requested
- assigned count
- held count
- blocked count

## Failure handling
- If DFM auth/session fails, stop and report blocked cases with auth reason.
- If owner lookup fails, do not guess; block only the affected cases.
- If any save operation times out, retry once with explicit verification; if still failing, block and report.

## Example prompts
- `/assign-cases apply this approved OOF mapping and return assigned/held/blocked with reasons`
- `/assign-cases move these cases to backups, but hold Brittany-owned cases until end of day`

## Safety notes
This skill changes ownership, which affects customer communication and SLA accountability. Only run with approved routing input and always provide an auditable per-case result.
