# Automation Workflow Catalog

Only autonomous/semi-autonomous recurring automations are tracked here.

| Name | ID | Type | Enabled | Schedule |
|---|---|---|---|---|
| HeartBeatTop5 daily backlog priorities | `722pdalvmwax7mj5` | Semi-autonomous | Yes | every weekday at 10:30am |
| Aggressive Approach Monday prompt | `i73slgt9mwax7o5k` | Semi-autonomous | Yes | every Monday at 9:00am |
| AVA Hybrid BI Sev A alert monitor | `hhd7ubxfmwax7qnm` | Autonomous | Yes | cron: `0,30 9-16 * * 1-5` |
| walkabout-live-casebuddy-v4-hotfix | `znvbjhlhmwchu1ie` | Autonomous | Yes | cron: `0,30 9-16 * * 1-5` |
| CaseBuddy API Misroute Queue Watcher | `k27h8pc9mwax7ndw` | Autonomous | No | every 15 minutes |
| SEV A TRACKER | `no2r8z50mwax7px1` | Autonomous | No | every hour |

## Notes

- One-shot probes/diagnostics are intentionally excluded from this catalog. See `../excluded.md`.
- Each workflow folder includes full operational intent and the exact run prompt text.
