# OOF Assign

## One-line summary
Assign out-of-office support cases to suitable backups.

## Full description
Use this skill to assign OOF cases based on DFM case facts, product skill fit, current caseload caps, GCC entitlement, and TA routing rules. It helps select backups while avoiding overloaded, unavailable, or unsuitable engineers.

## When to use
- An engineer is out of office.
- Cases need temporary backup owners.
- Backup selection must consider skill and capacity.

## Inputs
- OOF engineer or case list.
- Backup pool or assignment rules.
- Dates and constraints.

## Outputs
- Recommended backup assignments.
- Held/skipped cases.
- Rationale for each decision.

## Example prompt
`/oof-assign assign these cases while Alice is OOF`

## Safety notes
Do not assign GCC cases to non-eligible resources.
