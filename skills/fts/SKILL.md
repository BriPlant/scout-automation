# FTS

## One-line summary
Validate Follow the Sun handovers and recommend receiving engineers.

## Full description
Use this skill for Follow the Sun case handover across Power BI, Fabric, SQL BI, SSRS/RS, SSAS/AS, and AAS support cases. It validates whether FTS is appropriate, checks the linked case facts, confirms target region and customer availability, reviews live schedule/capacity, and recommends a receiving engineer only when the handover is valid.

## When to use
- A case has an FTS request.
- You need to know whether to accept, reject, or correct a handover.
- You need the best receiving engineer based on schedule, capacity, product fit, and routing rules.

## Inputs
- Case IDs.
- FTS links when available.
- Product, severity, and target region if known.

## Outputs
- Cases to hand over.
- Cases not to hand over.
- Required corrections before handover.
- Capacity notes and receiving engineer recommendation.

## Example prompt
`/fts Power BI | Sev B | FTS to NASA | 2609100010000354 | FTS Link: <link>`

## Safety notes
Do not send customer emails, Teams messages, or update case content without preview and confirmation.
