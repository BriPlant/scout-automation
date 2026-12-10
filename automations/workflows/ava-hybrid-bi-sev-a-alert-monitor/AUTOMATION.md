# AVA Hybrid BI Sev A alert monitor

## Metadata

- **Automation ID:** `hhd7ubxfmwax7qnm`
- **Enabled:** `true`
- **Trigger type:** `schedule`
- **Schedule:** `cron: 0,30 9-16 * * 1-5`
- **Autonomy class:** **Autonomous**

## Purpose

Continuously monitor a designated Ava Teams chat for recent Hybrid BI Alert cards that indicate Sev A, then notify Brittany with urgency and key identifiers.

## Output contract

- If matching Sev A Hybrid BI alert appears in window, generate high-visibility notification.
- Include SR number when available.
- Ignore non-Sev-A and non-Hybrid-BI noise.

## Guardrails

- Read-only chat monitoring.
- No replies/posts to Teams chats by the automation.
- No notification on clean cycles except explicit read errors.
