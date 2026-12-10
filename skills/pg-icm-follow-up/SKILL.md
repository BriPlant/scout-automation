# PG IcM Follow Up

## One-line summary
Manage Waiting for Product Team cases with PG/IcM follow-up and cadence.

## Full description
Use this skill when a support case is blocked on PG, bug, or IcM action. It checks DFM, Teams, and IcM context where available, identifies idle dependencies, and prepares appropriate internal or customer cadence actions.

## When to use
- Case is in Waiting for Product Team.
- PG or IcM follow-up has gone stale.
- Customer needs a safe cadence update.

## Inputs
- Case ID.
- PG/IcM/bug link if known.
- Last customer update date.

## Outputs
- Current dependency status.
- Internal follow-up draft.
- Customer cadence recommendation.

## Example prompt
`/pg-icm-follow-up 2609140050001602`

## Safety notes
Keep internal-only PG/IcM details out of customer-facing messages unless approved.
