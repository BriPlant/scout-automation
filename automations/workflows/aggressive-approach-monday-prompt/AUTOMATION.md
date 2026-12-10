# Aggressive Approach Monday prompt

## Metadata

- **Automation ID:** `i73slgt9mwax7o5k`
- **Enabled:** `true`
- **Trigger type:** `schedule`
- **Schedule:** `every Monday at 9:00am`
- **Autonomy class:** **Semi-autonomous** (scheduled kickoff reminder)

## Purpose

Kick off Monday Aggressive Approach by prompting Brittany to provide the first engineer case list and follow the expected Monday execution sequence.

## Detailed workflow logic

1. **Scheduled kickoff**  
   Runs every Monday at 9:00 AM ET.

2. **Prompt dispatch**  
   Sends a structured reminder that requests the first engineer case list.

3. **Execution framing**  
   Embeds the required Monday sequence in the prompt so the downstream run starts with the expected order:
   - run JIT/status checks
   - identify close-push follow-ups
   - stage/send approved emails
   - prepare/send engineer case-status chart
   - then move to next engineer

4. **Handoff boundary**  
   Stops after kickoff. Actual case operations are performed by the follow-on human-driven flow.

## Input and output expectations

- **Input:** none at trigger time (schedule-driven).
- **Output:** one kickoff prompt with explicit Monday run sequence and request for first engineer list.
- **Side effects:** none on case records.

## Why this remains semi-autonomous

- Autonomous trigger + reminder generation.
- Human must supply case list and approve any subsequent outbound operations.

## Guardrails

- Reminder-only behavior.
- No outbound case actions, sends, or data mutations.
- No synthetic case analysis when no case list is provided.
