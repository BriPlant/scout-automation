# Auto JIT

## One-line summary
Request DFM/DTM JIT access for approved engineers and report per-case status.

## Full description
Use this skill when engineers need just-in-time access to support cases before working them. The skill processes case IDs, validates the intended engineer/request context, submits the JIT request where supported, and reports which cases were approved, pending, blocked, or failed.

## When to use
- An engineer needs access to one or more support cases.
- A backlog or handoff list requires JIT before work can begin.
- You need a per-case JIT status report.

## Inputs
- Support case IDs.
- Approved engineer identity or alias.
- Any special access context required by the team process.

## Outputs
- JIT request result per case.
- Failures or blocked cases with reason.
- Next action for cases that still need access.

## Example prompt
`/auto-jit request access for alice on 2609100010000354, 2609110040009138`

## Safety notes
Only request access for approved engineers and legitimate work purposes.
