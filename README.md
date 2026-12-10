# Scout Automation Skills Repository

This repository is a GitHub-ready catalog of Scout skills with a consistent structure for definition, examples, validation notes, and change tracking.

## Repository structure

```text
scout-automation/
├── skills/
│   └── <skill-name>/
│       ├── SKILL.md
│       ├── examples/
│       │   └── example.md
│       ├── tests/
│       │   └── README.md
│       └── CHANGELOG.md
├── automations/
│   ├── schedules/
│   └── triggers/
├── shared/
│   ├── connecting/
│   ├── next-best-action/
│   └── approval-templates/
├── config/
├── docs/
│   ├── images/
│   ├── adoption.md
│   └── observability.md
└── README.md
```

## Notes

- Each skill has a dedicated folder and reusable validation skeleton.
- `docs/images/` includes the uploaded presentation screenshots used as visual examples.
- `skills/trajectory-donation-for-eval/SKILL.md` is a placeholder and should be replaced with an exported definition.
