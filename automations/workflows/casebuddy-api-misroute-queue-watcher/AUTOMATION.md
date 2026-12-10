# CaseBuddy API Misroute Queue Watcher

## Metadata

- **Automation ID:** `k27h8pc9mwax7ndw`
- **Enabled:** `false`
- **Trigger type:** `schedule`
- **Schedule:** `every 15 minutes`
- **Autonomy class:** **Autonomous**

## Purpose

Run a fixed headless watcher that reads CaseBuddy Global Misroute queue cache, enriches cases through MSaaS APIs, and alerts only for confirmed Americas Power BI/Fabric misroutes.

## Detailed workflow logic

1. **Timed execution**  
   Runs every 15 minutes (currently disabled but documented as production-ready behavior).

2. **Script invocation**  
   Executes fixed PowerShell watcher script:
   `C:\Users\brplant\AppData\Local\CaseBuddy\ScoutGlobalMisrouteWatcher.ps1`

3. **Case enrichment phase**  
   Script decrypts local CaseBuddy misroute cache and validates candidate cases through MSaaS Case APIs using support identity context.

4. **Classification gate**  
   A case is considered actionable only if it is a confirmed Americas Power BI/Fabric misroute under script criteria.

5. **Output parsing rule**  
   Automation reads script output prefix and applies strict branching:
   - `MATCH: Americas Power BI/Fabric misroute found...` -> send Teams notification with exact output body
   - `No confirmed matching...` -> no Teams notification
   - `BLOCKED:` -> no Teams notification, retain run history only

## Output contract

- Returns script output exactly in run history.
- Emits Teams alert only for confirmed `MATCH` prefix.
- Maintains low-noise behavior by suppressing non-match/blocked notifications.

## Guardrails

- Read-only script behavior.
- No customer-private detail leakage in automation output.
- No broadened matching beyond script-validated criteria.
