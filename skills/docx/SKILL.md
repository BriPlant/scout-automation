---
name: docx
description: "Use when a Word document or template (`.docx` or `.dotx`) is involved, or when a report, memo, letter, proposal, or reusable template is requested as a Word document/template file, including creating new `.docx` documents with Office Agent or reading, analyzing, editing, repairing, or converting existing `.docx` or `.dotx` files."
license: Proprietary. LICENSE.txt has complete terms
---

# DOCX Skill

## Official Creation Path

For requests to create a new Word document or other new `.docx` artifact, including a report, memo, letter, or proposal requested as a Word document or `.docx` file, use Office Agent `generate_artifact` instead of generating the file locally.

1. Call the Office Agent `generate_artifact` tool.
2. Pass the user's creation request as `taskDescription`.
3. Do not invent conversation IDs, sensitivity labels, annotations, or app metadata. Scout supplies supported metadata out of band.
4. If Office Agent is unavailable or not authenticated, tell the user to install **Office Agent** from Extensions and sign in to Microsoft 365 before creating the document.

## Official Editing Path

For requests to modify an Office Agent-created document, or an existing `.docx` reachable by a shareable URL, use Office Agent `edit_artifact` instead of recreating the document.

1. Call the Office Agent `edit_artifact` tool.
2. Pass the requested changes as `taskDescription` and the document URL as `artifactUrl`. Prefer the `resource_link.uri` returned by an earlier Office Agent call; otherwise use the shareable URL supplied by the user.
3. Do not invent conversation IDs, sensitivity labels, annotations, or app metadata. Scout supplies supported metadata out of band.

Use local document tooling when the user explicitly asks for a local/offline `.docx` or `.dotx` file, when the requested deliverable is a `.dotx` template, or when they are reading, analyzing, editing, repairing, or converting an existing local `.docx` or `.dotx`. Before using local tooling for any of these cases, read [SKILL.local.md](SKILL.local.md) and follow its detailed local requirements.

## Local Creation & Existing Document Workflows

- For explicitly local/offline `.docx` creation, generate the `.docx` with local document tooling.
- For explicitly local/offline `.dotx` creation, generate the `.dotx` locally and preserve template semantics rather than converting it into a `.docx`.
- For reading or extracting text from an existing local `.docx` or `.dotx`, use the bundled local document workflows.
- For modifying an existing local `.docx` or `.dotx`, preserve the original document or template structure and make targeted edits rather than recreating the file from scratch.
- For repairing or converting an existing local `.docx` or `.dotx`, keep the source document or template intact and verify the requested output format.
- For SharePoint or OneDrive-hosted documents or templates, use WorkIQ Ask for reading or summarization; do not route cloud-hosted `.docx` or `.dotx` files into local download or parsing workflows just to read them.
- For modifying a SharePoint or OneDrive-hosted `.docx` with a shareable URL, use Office Agent `edit_artifact`. Use Office web editing for templates or when no shareable URL is available.
