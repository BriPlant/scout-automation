# Triggers

Current production automations in this repository are all **schedule-triggered**.

## Trigger model in use

- `triggerType = schedule`
- No condition-triggered automations are currently part of the active catalog.
- One-shot diagnostics are documented in `../excluded.md` and intentionally not part of recurring workflow docs.

## Trigger-to-workflow map

| Trigger | Workflows |
|---|---|
| Weekday fixed-time | HeartBeatTop5 daily backlog priorities, Aggressive Approach Monday prompt |
| Weekday cron polling | AVA Hybrid BI Sev A alert monitor, walkabout-live-casebuddy-v4-hotfix |
| Interval polling | CaseBuddy API Misroute Queue Watcher, SEV A TRACKER |
