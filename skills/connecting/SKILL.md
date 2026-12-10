# Connecting

## One-line summary
Establish and reuse a DFM/Dataverse authentication connection.

## Full description
Use this skill when DFM-backed workflows need an authenticated Dataverse or DFM connection. It helps establish access with an approved account and reuses the connection for related support workflows.

## When to use
- DFM actions fail because the connection is missing or expired.
- A workflow needs case data from Dataverse.
- You need to confirm DFM connectivity before running a case skill.

## Inputs
- Approved DFM-capable account context.
- Target environment if needed.

## Outputs
- Connection status.
- Authentication guidance.
- Next step if access is blocked.

## Example prompt
`/connecting set up my DFM connection`

## Safety notes
Never share passwords, tokens, or secrets. Use approved authentication flows only.
