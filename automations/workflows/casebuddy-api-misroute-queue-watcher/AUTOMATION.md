# CaseBuddy API Misroute Queue Watcher

## Metadata

- **Automation ID:** `k27h8pc9mwax7ndw`
- **Enabled:** `false`
- **Trigger type:** `schedule`
- **Schedule:** `every 15 minutes`
- **Autonomy class:** **Autonomous**

## Purpose

Run a fixed headless watcher that reads CaseBuddy Global Misroute queue cache, enriches cases through MSaaS APIs, and alerts only for confirmed Americas Power BI/Fabric misroutes.

## Behavior contract

- Execute watcher script.
- Return output exactly.
- Send Teams notification only when output begins with exact match prefix for confirmed finding.
- Suppress notifications for no-match/blocked states.

## Guardrails

- Read-only script behavior.
- No customer-private detail leakage in automation output.
