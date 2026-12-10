---
name: pptx
description: "Use when a PowerPoint presentation (.pptx), presentation, slides, slide deck, or deck task is involved, including creating new presentations with Office Agent, reading or summarizing a OneDrive or SharePoint-hosted deck with WorkIQ Ask, editing a cloud-hosted deck via the SharePoint workflow, or reading, extracting, analyzing, editing, designing, or QAing a local `.pptx`."
license: Proprietary. LICENSE.txt has complete terms
---

# PPTX Skill

Use this Office entry point to route PowerPoint work correctly.

## Quick Reference

| Task                                            | Route                                                                                   |
| ----------------------------------------------- | --------------------------------------------------------------------------------------- |
| SharePoint or OneDrive deck — read or summarize | Use WorkIQ Ask first; do not download, unzip, or locally parse the cloud-hosted `.pptx` |
| SharePoint or OneDrive deck — edit              | Use Office Agent `edit_artifact` with a shareable URL                                   |
| Create a new presentation                       | Use Office Agent `generate_artifact`                                                    |
| Local `.pptx` reading, editing, or creation     | Read [presentation-guide.md](presentation-guide.md)                                     |
| Local design or QA                              | Read [presentation-guide.md](presentation-guide.md)                                     |

## Official Creation Path

For requests to create a new PowerPoint presentation, slide deck, or other `.pptx` artifact, use Office Agent `generate_artifact` instead of generating the file locally.

1. Call the Office Agent `generate_artifact` tool.
2. Pass the user's creation request as `taskDescription`.
3. Do not invent conversation IDs, sensitivity labels, annotations, or app metadata. Scout supplies supported metadata out of band.
4. If Office Agent is unavailable or not authenticated, tell the user to install **Office Agent** from Extensions and sign in to Microsoft 365 before creating the presentation.

## Official Editing Path

For requests to modify an Office Agent-created presentation, or an existing `.pptx` reachable by a shareable URL, use Office Agent `edit_artifact` instead of recreating the deck.

1. Call the Office Agent `edit_artifact` tool.
2. Pass the requested changes as `taskDescription` and the deck URL as `artifactUrl`. Prefer the `resource_link.uri` returned by an earlier Office Agent call; otherwise use the shareable URL supplied by the user.
3. Do not invent conversation IDs, sensitivity labels, annotations, or app metadata. Scout supplies supported metadata out of band.

## Cloud Reading and Summarization

For reading or summarizing a PowerPoint deck stored in OneDrive or SharePoint, use WorkIQ Ask as the primary path.

- Ask grounded questions using the folder path and filename, or pass the exact cloud URL when available.
- Do not download, unzip, parse XML, or run local document-conversion tooling just to read or summarize a cloud-hosted `.pptx`.
- If WorkIQ cannot access the deck, report the access or usage-rights limitation instead of trying to crack a synced copy locally.

Use local tooling when the user explicitly asks for local/offline creation, or when they are reading, analyzing, editing, repairing, designing, QA-ing, or converting an existing local `.pptx`.

## Local PowerPoint Workflows

For detailed local reading, editing, local creation, design, and QA, use [presentation-guide.md](presentation-guide.md).

If a SharePoint or OneDrive presentation has no shareable URL, read [sharepoint.md](sharepoint.md) before editing. Use [presentation-guide.md](presentation-guide.md) only for genuinely local `.pptx` files or for the guarded local fallback described in [sharepoint.md](sharepoint.md).
