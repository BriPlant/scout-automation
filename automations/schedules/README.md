# Schedules

Timezone baseline: `America/New_York` unless an automation explicitly states otherwise.

## Active recurring schedules

| Automation | Schedule |
|---|---|
| HeartBeatTop5 daily backlog priorities | every weekday at 10:30am |
| Aggressive Approach Monday prompt | every Monday at 9:00am |
| AVA Hybrid BI Sev A alert monitor | cron: `0,30 9-16 * * 1-5` |
| walkabout-live-casebuddy-v4-hotfix | cron: `0,30 9-16 * * 1-5` |

## Defined but currently disabled

| Automation | Schedule |
|---|---|
| CaseBuddy API Misroute Queue Watcher | every 15 minutes |
| SEV A TRACKER | every hour |

## Cron reference used in this repo

- `0,30 9-16 * * 1-5` = every 30 minutes from 9:00 through 16:30, Monday-Friday.
