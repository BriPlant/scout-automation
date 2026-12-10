---
name: xlsx
description: "Use when a spreadsheet, workbook, or template (`.xlsx`, `.xltx`, `.xlsm`, `.csv`, or `.tsv`) file is involved, or when a table, tracker, budget, report, chart, workbook, or template is requested as a spreadsheet artifact, including creating new `.xlsx` workbooks with Office Agent or reading, analyzing, cleaning, editing, charting, or converting spreadsheet data."
license: Proprietary. LICENSE.txt has complete terms
---

# XLSX Skill

## Official Creation Path

For requests to create a new Excel workbook or other new `.xlsx` artifact, including a table, tracker, budget, report, or chart requested as a spreadsheet or workbook, use Office Agent `generate_artifact` instead of generating the file locally.

1. Call the Office Agent `generate_artifact` tool.
2. Pass the user's creation request as `taskDescription`.
3. Do not invent conversation IDs, sensitivity labels, annotations, or app metadata. Scout supplies supported metadata out of band.
4. If Office Agent is unavailable or not authenticated, tell the user to install **Office Agent** from Extensions and sign in to Microsoft 365 before creating the spreadsheet.

## Official Editing Path

For requests to modify an Office Agent-created workbook, or an existing `.xlsx` reachable by a shareable URL, use Office Agent `edit_artifact` instead of recreating the workbook.

1. Call the Office Agent `edit_artifact` tool.
2. Pass the requested changes as `taskDescription` and the workbook URL as `artifactUrl`. Prefer the `resource_link.uri` returned by an earlier Office Agent call; otherwise use the shareable URL supplied by the user.
3. Do not invent conversation IDs, sensitivity labels, annotations, or app metadata. Scout supplies supported metadata out of band.

Use local spreadsheet tooling when the user explicitly asks for a local/offline file, when the requested deliverable is an `.xltx` template, CSV, TSV, or macro-enabled `.xlsm` file, or when they are reading, analyzing, cleaning, editing, repairing, charting, or converting an existing local spreadsheet, template, CSV, or TSV file. Before using local tooling for any of these cases, read [SKILL.local.md](SKILL.local.md) and follow its detailed local requirements.

## Local Creation & Existing Spreadsheet Workflows

- For explicitly local/offline `.xlsx` creation, create an `.xlsx` workbook with local spreadsheet tooling.
- For explicitly local/offline `.xltx` creation, create an `.xltx` template with local spreadsheet tooling and preserve template semantics rather than converting it into a workbook.
- For explicitly local/offline CSV or TSV creation, create the requested delimited format with local spreadsheet tooling.
- For explicitly local/offline `.xlsm` creation, keep the workbook macro-enabled and preserve the macro structure with local spreadsheet tooling.
- For reading or cleaning existing local spreadsheets or templates, inspect workbook sheets, headers, formulas, and data types before editing.
- For modifying an existing local workbook or template, preserve formulas, workbook/template structure, formatting, charts, and macros unless the user asks to replace them.
- For CSV or TSV cleanup, normalize malformed rows into the requested local spreadsheet deliverable.
- For SharePoint or OneDrive-hosted spreadsheets or templates, use WorkIQ Ask for reading or summarization; do not route cloud-hosted `.xlsx`, `.xltx`, `.xlsm`, `.csv`, or `.tsv` files into local download or parsing workflows just to read them.
- For modifying a SharePoint or OneDrive-hosted `.xlsx` with a shareable URL, use Office Agent `edit_artifact`. Use Office web editing for other spreadsheet formats or when no shareable URL is available.
