# Aggressive Approach Monday prompt

## Metadata

- **Automation ID:** `i73slgt9mwax7o5k`
- **Enabled:** `true`
- **Trigger type:** `schedule`
- **Schedule:** `every Monday at 9:00am`
- **Autonomy class:** **Semi-autonomous** (scheduled kickoff reminder)

## Purpose

Kick off Monday Aggressive Approach by prompting Brittany to provide the first engineer case list and follow the expected Monday execution sequence.

## Behavior

- Sends a structured kickoff prompt.
- Does not execute case operations itself.
- Acts as the weekly starter for a human-driven flow.

## Guardrails

- Reminder-only behavior.
- No outbound case actions, sends, or data mutations.
