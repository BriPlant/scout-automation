# Add Status Note

## One-line summary
Generate readable, evidence-based DFM status notes for support cases.

## Full description
Use this skill when a support case needs a clean status note that explains current state, blockers, aging risk, and recent evidence in a way that is easy for other engineers, TAs, and managers to understand. The skill reviews the case context, identifies meaningful progress or lack of progress, and prepares a concise note suitable for DFM.

## When to use
- A case needs an updated status note.
- Aging or blocker history needs to be summarized.
- The current case state is hard to understand from raw timeline entries.

## Inputs
- One or more support case IDs.
- Any specific note goal, blocker, or audience context.

## Outputs
- Draft DFM status note.
- Evidence summary.
- Aging/blocker callouts and recommended next action.

## Example prompt
`/add-status-note 2609140050001602`

## Safety notes
Do not add private customer details unless they are appropriate for the DFM case record. Review before saving visible notes.
