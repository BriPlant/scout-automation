# AVA Hybrid BI Sev A alert monitor

## Metadata

- **Automation ID:** `hhd7ubxfmwax7qnm`
- **Enabled:** `true`
- **Trigger type:** `schedule`
- **Schedule:** `cron: 0,30 9-16 * * 1-5`
- **Autonomy class:** **Autonomous**

## Purpose

Continuously monitor a designated Ava Teams chat for recent Hybrid BI Alert cards that indicate Sev A, then notify Brittany with urgency and key identifiers.

## Detailed workflow logic

1. **Scheduled poll window**  
   Runs every 30 minutes during weekday business hours (`0,30 9-16 * * 1-5`).

2. **Recent-message retrieval**  
   Reads sufficient chat history to cover the last 35 minutes of messages.

3. **Signal extraction**  
   Inspects both:
   - message summary/body text
   - adaptive card attachment content

4. **Strict match criteria**  
   Triggers only when both conditions are true:
   - content indicates `Hybrid BI Alert`
   - content indicates `Sev A` (including `(Sev A)`)

5. **Noise suppression**  
   Explicitly ignores:
   - Sev B/Sev C entries
   - queue/list-case chatter
   - cards that do not reference Hybrid BI Alert

6. **Notification emit**  
   Sends a high-priority internal alert to Brittany directing review/acknowledge/join-swarm action, including SR number when present.

## Output contract

- If matching Sev A Hybrid BI alert appears in window, generate high-visibility notification.
- Include SR number when available.
- Ignore non-Sev-A and non-Hybrid-BI noise.
- If no match exists, stay silent.

## Guardrails

- Read-only chat monitoring.
- No replies/posts to Teams chats by the automation.
- No notification on clean cycles except explicit read errors.

## Failure behavior

- If chat read fails, report operational error explicitly.
- Do not emit Sev A alert notifications when detection confidence is ambiguous.
