# HeartBeatTop5 daily backlog priorities

## Metadata

- **Automation ID:** `722pdalvmwax7mj5`
- **Enabled:** `true`
- **Trigger type:** `schedule`
- **Schedule:** `every weekday at 10:30am`
- **Autonomy class:** **Semi-autonomous** (asks for case list, then runs end-to-end)

## Purpose

Run the `/heartbeattop5` backlog-priority flow and produce a stable `BrisAutoBacklog.html` dashboard with actionable, editable output for customer emails, internal Teams pings, and bulk-copy workflows.

## Autonomy model

- It triggers automatically on schedule.
- It pauses for Brittany's case-list input.
- After input, it proceeds autonomously with analysis and dashboard generation.

## Detailed workflow logic

1. **Scheduled kickoff**  
   Starts every weekday at 10:30 AM ET.

2. **Human input gate**  
   Requests today's case list and blocks until provided.

3. **Case evidence collection**  
   Pulls data from DFM/OneSupport timelines, notes, email threads, activities, attachments, Teams context, and linked dependencies (IcM/ADO/wiki/TSG where relevant).

4. **Troubleshooting enforcement gate**  
   Cases still in active technical investigation are routed through deep `/troubleshooting` analysis before recommendation output is allowed.

5. **DTM/Nebula/JIT access handling**  
   For cases with upload/log signals, actively attempts DTM/Nebula evidence retrieval and JIT access before classifying a case as blocked by access.

6. **Action synthesis**  
   Builds case-specific next actions and classifies them into customer-facing drafts vs internal Teams pings.

7. **Readiness validation**  
   Marks items `READY` only when required routing/tracking metadata exists (supportmail alias, case-owner CC, target channel/person, etc.). Missing prerequisites are emitted as explicit blockers.

8. **Dashboard generation**  
   Updates stable `BrisAutoBacklog.html` with actionable cards, editable text, selection controls, and bulk-copy export blocks.

## Data sources and evidence requirements

- DFM/OneSupport case header, status, age, severity, owner.
- Full DFM timeline details and notes.
- Full inbound/outbound email thread content (not summary-only).
- Teams threads/chats/swarms linked by case/customer/TrackingID/engineer/IcM.
- Outlook thread fallback when DFM email bodies are incomplete.
- IcM/ADO/Standpoint/PG/wiki/TSG references when tied to active blockers.
- DTM/Nebula files for cases with upload/log indicators.

## Output contract

- Stable `BrisAutoBacklog.html` artifact.
- Views: Top 5 Today, Low Fruit, Troubleshooting Deep Dive, Internal Follow-ups/Teams Pings, Ready Replies, Not Found/Inventory Gaps.
- Per-card controls: checkbox, readiness badge, editable message body.
- Bulk controls: select all ready emails, select all ready pings, select visible, clear selection, copy selected.
- Copy-export payloads with structured fields (action type, case ID, recipients, subject, body, tracking fields, data gaps).
- Explicit confidence/access-gap notes when evidence is incomplete.

## Guardrails

- No outbound sends without explicit confirmation.
- Deep-thread accuracy required before surfacing user-actionable content.
- Troubleshooting/identifying cases must run deep-dive analysis before recommendations.
- DTM/Nebula/JIT paths must be actively attempted; missing access must be explicitly logged.

## Failure and degraded-mode behavior

- If required evidence sources are inaccessible, affected cases are marked with precise blocker text rather than guessed recommendations.
- If owner/recipient resolution fails, draft stays `NOT READY` with specific missing dependency.
- If thread-level accuracy cannot be established, output includes reduced-confidence labeling and exact missing sources.
