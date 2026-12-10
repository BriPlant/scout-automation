# Automations

This folder documents production automations that run autonomously or semi-autonomously in Scout.

## Scope rules

- Included: recurring automations that execute work without manual step-by-step operation.
- Included: reminder-style automations that are intentionally semi-autonomous (they trigger a human workflow).
- Excluded: one-shot diagnostics/probes and temporary experiments.

## Current catalog

See `workflows/README.md` for the index and per-automation folders.

## Folder structure

```text
automations/
├── workflows/
│   └── <automation-slug>/
│       ├── AUTOMATION.md
│       ├── prompt.md
│       └── CHANGELOG.md
├── schedules/
│   └── README.md
├── triggers/
│   └── README.md
└── excluded.md
```
