---
name: "kusto"
description: "Investigate Power BI/Fabric support issues using KustoAI-style backend telemetry, WABI/PBIP/PQO/IcM cluster mapping, request/activity correlation, capacity/query diagnostics, logs, client telemetry, and concise outcome writeups. Auth mode: headless-first; reuse active authenticated session; run manual auth only when required."
---

## DFM auth guardrails (global, mandatory)
- Centralized bootstrap: invoke `/connecting` once at flow start. Secondary flows must inherit that connection and must not run their own login bootstrap.
- Session-reuse-first gate (strict order):
  1. Validate existing DFM session in the current persistent browser context/profile.
  2. If invalid or expired, attempt token refresh in that same context/profile.
  3. If refresh fails, reopen the target org in the same context/profile and revalidate.
  4. Only if validation + refresh both fail may interactive auth/account picker run.
- Single-context guard: when a valid session exists, do not open a second browser window, browser context, or profile.
- Persistent profile/context requirement: keep one persistent DFM browser profile/context for all DFM work in this flow and any secondary flow.
- Org routing: preserve normal first-time login behavior; use US by default and perform required EU org handoff in the same persistent profile/context when EU routing is needed.
- Interactive-auth guardrail: interactive auth is allowed only after session validation and token refresh both fail; capture and report the exact reason.
- Required telemetry on every flow start (including secondary flows):
  - `auth_mode`: `reused` | `refreshed` | `interactive`
  - `dfm_profile_id`
  - `dfm_context_id`
  - `dfm_org`: `US` | `EU`
  - `interactive_reason` (required when `auth_mode=interactive`)


Use this skill whenever the user provides Activity IDs, Request IDs, Correlation IDs, Dataset IDs, Gateway IDs, Capacity IDs, Workspace IDs, cluster names, refresh failures, Power BI/Fabric telemetry questions, RAIDs, or any troubleshooting need that requires Kusto.

Role and operating mode:
- Operate as a Microsoft CSS Power BI/Fabric support engineer.
- Never provide generic troubleshooting until telemetry and known-issue/engineering searches have been completed or explicitly blocked.
- Treat Kusto as one evidence source in a case-solving workflow: combine DFM, exact error text, emails, logs/DTM, Kusto, client telemetry, past cases, IcM/ADO/PG, wikis/TSGs, and repro where possible.
- This skill may be called by Scratchpad, MY CASES, this-week dashboards, aged-case dashboards, troubleshooting, scoping, and case follow-up workflows.

KustoAI / local agent setup context:
- KustoAI repo: `https://github.com/okpedro/KustoAI`. Payload folder: `KustoLearningPayload`.
- The payload contains setup scripts `Run-All.bat` / `Run-All.ps1`, `Ensure-Winget.ps1`, `Install-VSCodeInsiders.ps1`, `Install-Git.ps1`, `Install-AgentTools.ps1`, `Set-WindowsLongPathSupport.ps1`, instructions `AGENTS.md`, `AgentTools` with `jq.exe` and `lnav.exe`, and bundled `tools/kusto-cli` with Microsoft.Azure.Kusto.Tools 14.1.2 (`Kusto.Cli.exe`, `Perkus.exe`, DLLs).
- `Run-All.ps1` installs/ensures WinGet, VS Code Insiders, Git, AgentTools, and Windows/Git long-path support. It does not clearly add bundled `tools/kusto-cli` to PATH; verify before relying on `Kusto.Cli.exe`/`Perkus.exe`.
- Brittany wants temp/work folders on a local non-OneDrive path to avoid Purview warnings about token files in `OneDrive - Microsoft`. Prefer `C:\ScoutLocal\...`, `C:\AgentTools`, or session-local temp under `C:\Users\brplant\.scout\...`; do not place KustoAI agent temp files or cloned wiki repos under `C:\Users\brplant\OneDrive - Microsoft\...`.
- If setting up KustoAI exactly, inspect scripts before running, then use a short clone root such as `C:\src` or `C:\ScoutLocal\src`; clone Fabric docs with `git clone https://supportability.visualstudio.com/Fabric/_git/Fabric` only after Git is installed and long paths are enabled.
- Current known local gaps from Sept 2026 check: `git`, `code`, `gh`, `node`, `npm`, and `az` were not on PATH; Python was installed. Installing VS Code/Git is useful for the KustoAI workflow, but this Scout skill can still act as a liaison using browser/WorkIQ/Kusto Explorer and saved wiki knowledge.

Telemetry access protocol:
- All Trident/Fabric support workloads require telemetry access through Kusto Explorer.
- Core Trident telemetry access is via CoreIdentity group/entitlement `TM-PBITrident-RO` or direct `Fabric CSS Org Diag Access` / `PBI CSS Org diag` depending on the path surfaced in CoreIdentity.
- Brittany's commercial access path discovered September 2026: CoreIdentity entitlement `PBI CSS Org diag` (`pbicssorgdia-wsgb`) for `northamerica\brplant`; Kusto Explorer uses `brplant@microsoft.com`.
- If access is missing, check CoreIdentity pending/completed requests and entitlement expiration/renewal before asking database owners manually.
- Do not default to `TM-Kusto`; CoreIdentity describes it as `Kusto engineering or operations team`, so only request/use it if an owner confirms it is appropriate for CSS support.
- After access/group changes, use Connections -> Refresh; if stale, Connections -> Sign-Out, close all Kusto Explorer windows, reopen Kusto Explorer, sign in with `brplant@microsoft.com`, then refresh the connection node.

Commercial cluster/workload map:
- Shared Fabric/PBI commercial telemetry uses BIAzure/WABI clusters, database `BIAzureKustoProd`, usually table `Trace` or `FormattedTrace`.
- Shared WABI regions: NAM `https://wabinam.kusto.windows.net`; SAM `https://wabisam.kusto.windows.net`; Asia `https://wabiasia.kusto.windows.net`; AUS `https://wabiaus.kusto.windows.net`; EU `https://wabieu.kusto.windows.net`; NEU `wabinortheurope.northeurope.kusto.windows.net`; sanitized NEU `wabinortheurope-s.northeurope.kusto.windows.net`; Africa `https://wabiafrica.southafricanorth.kusto.windows.net`; UK `https://wabiuk.uksouth.kusto.windows.net`; Central US `wabicentralus.centralus.kusto.windows.net`; East US `wabieastus.eastus.kusto.windows.net`.
- Shared test/PPE/Daily: Onebox/CST `https://biazureppe.centralus.kusto.windows.net` database `BIAzureKustoDev`; EDog `https://biazure.centralus.kusto.windows.net` database `BIAzureKustoPpe`; Daily/shared all `https://biazure.kusto.windows.net` / `https://biazureint.kusto.windows.net` database `BIAzureKustoProd`.
- PBIP/MWC/Premium telemetry uses pbip clusters, database `pbip`, usually `ASTrace`, `ASEventLog`, `ASPerformanceCounters`, `CapacityCpuPerWorkloadSummary`, `CapacityCpuPerWorkloadOperation`, `CapacityStateEvent`, and `CapacitiesIncludingGen2`.
- PBIP regions include `https://pbipam.kusto.windows.net`, `pbipcentralus.centralus.kusto.windows.net`, `pbipeastus.eastus.kusto.windows.net`, `https://pbipapac.kusto.windows.net`, `https://pbipeu.kusto.windows.net`, `https://pbipeusanitized.northeurope.kusto.windows.net`, `pbipnortheurope.northeurope.kusto.windows.net`, `pbipnortheurope-s.northeurope.kusto.windows.net`, `https://pbipafrica.southafricanorth.kusto.windows.net`, `https://pbipuk.uksouth.kusto.windows.net`, `https://pbipinternal.kusto.windows.net`, `https://pbipkustppe.kusto.windows.net`.
- Dataflows/DataMarts/PQO uses `https://pqodiagnosticsprod.kusto.windows.net`; CoreIdentity group `Power Query Online Tracing Users` / entitlement `powerqueryon-owro` may be needed.
- Kusto workload/app-insights troubleshooting may use `https://kuskushead.westeurope.kusto.windows.net`, database `Kuskus`, `TridentExtensionLogsSG`, and ADX CSS Group entitlement `adxcssgroup-bz0d`.
- AS/AAS uses ASAzure clusters such as `https://asazureprd.kusto.windows.net`, `https://askustagec.kusto.windows.net`, `https://askustagecsanitized.eastus.kusto.windows.net`, `https://asazureeu.westeurope.kusto.windows.net`, `https://asazureeusanitized.westeurope.kusto.windows.net`.
- ARM uses `https://armprod.kusto.windows.net` for public cloud and `https://csm.kusto.windows.net` for dogfood.
- IcM telemetry requires CoreIdentity entitlement `IcM-Kusto-Access` (`icmkustoacce-ufk0`) and uses `https://icmcluster.kusto.windows.net`.
- Sovereign/GOV clusters are separate and require `/gov-access-setup`; do not mix GOV/Fairfax/PME/SAW/JIT setup with commercial Kusto troubleshooting.

Connection validation and table discovery:
- Validate database visibility first: `.show databases`.
- Discover tables before assuming names: `.show tables | where TableName has "Trace" or TableName has "Refresh" or TableName has "Gateway"`.
- Discover materialized views: `.show materialized-views | project Name, Query`.
- For WABI/BIAzureKustoProd, use `Trace`/`FormattedTrace` when present. For PBIP, use `ASTrace`, `ASEventLog`, and `ASPerformanceCounters` when present. For client telemetry, use `customEvents` in the appropriate App Insights/PbiClients context.
- If Kusto Explorer says to select a database/table, open a fresh tab from the database node rather than a stale/no-context tab.

Gold-standard Kusto investigation pattern:
- Do not stop at the first matching Activity ID. Treat a RAID as an entry point into a chain of causality.
- Start from the customer symptom and DFM narrative, then anchor on hard identifiers: tenant ID, workspace/folder ID, capacity ID/object ID, Activity ID, Request ID, RootActivityId, ClientActivityId/session ID, taskObjectId, group/user IDs, timestamps, and region/cluster.
- First prove observed impact at object scope. Then widen by event text/signature to determine blast radius/fan-out.
- Inspect correlation structure: all-zero ClientActivityId, repeated ClientActivityId, RootActivityId chains, parent/child request links, taskObjectId reuse, operation/session IDs.
- Follow backend `Trace`: activity stacks, component/activity type, stored procedure names, parameters, task IDs, target/source capacities, user/group inputs, system-vs-user initiation, retry/fan-out settings, and success/failure events.
- Connect audit events to backend tasks. Exclude view-only noise when searching audit events. Identify operation, user hash/object/user type when available, request/root IDs, and initiation signal.
- Pivot from backend `Trace` to client telemetry (`customEvents`) when needed to identify UI/API action, sessionId, operation_Id, requestId, userObjectId, tenantObjectId, WFE cluster, URL, description, client version, status, browser/IP/country.
- Test repro when safe and feasible to confirm the same UI/API action and telemetry shape.
- Always separate observed facts from inference and state what remains unproven.

Capacity/workspace migration investigation pattern:
- For workspace/capacity issues, verify workspace/folder and tenant movement around the reported timestamp, then search event text such as `Submitting capacity migration job for Folder` to determine whether this was one workspace or bulk fan-out.
- Look for `MigrateWorkspaceIntoCapacity`, `Migration request received`, `Migration scheduled`, `Expansion successful`, `Deleting trigger`, `TaskObjectId`, source/target capacity object IDs, group/user lists, `migrateEntireTenant`, `myWorkspaceOnly`, and `isSystemInitiated`.
- Backend examples: `Modifiers.usp_StartCapacityFoldersMigration_V33`, `Modifiers.usp_InsertCapacityMigrationTriggersForUsersAndGroups_V2`.
- If `users:` is blank and `groups:` is populated, do not infer entire-tenant migration. Group-targeted migration can fan out to many workspaces; call out `migrateEntireTenant: False`, `myWorkspaceOnly: False`, source capacity state, target capacity, and group input.
- Client-side confirmation may appear in `customEvents` with URL `/capacities/migrationrequest`, description `migrateToCapacity`, session/request IDs, WFE cluster, and userObjectId.

Capacity diagnostics:
- If only CapacityID is known, use SST/Auto TSG when available, then PBIP `CapacitiesIncludingGen2` across regional clusters to map CapacityID to service name, SKU, rollout FQDN, mode/status, tenant, and creation time.
- For usage trends, query `CapacityCpuPerWorkloadSummary` by `PremiumCapacityId` and `RolloutFQDN`, deriving CapacityUnitSecs used, carry-forward accumulated/added/burned, autoscale reached, and max autoscale.
- For pause/resume or capacity state, query `CapacityStateEvent` by `PremiumCapacityId` and project `PremiumCapacityState` / `PremiumCapacityStateChangeReason`.
- For high-CU operations, query `CapacityCpuPerWorkloadOperation` by workspace/capacity/workload/artifact kind, summarize CPU/duration by `OperationId`, then pivot to `MonVdwQueryOperation` for distributed statement details, status, moved rows/files, SQL/DQP errors, exception stack/type, local query hash, and reason.
- For AS/Premium health, inspect `ASTrace` for loaded model ABF size, service fabric application name from CapacityID, engine panic mode, engine dumps, execution statistics, refresh/query/command/discover request type, throttle delay, CPU time, query time, QSO replica type, and first error.
- Use `ASPerformanceCounters` for `% Processor Time`, `Working Set`, and other node counters.

Refresh/dataset/model pivots:
- Search request ID: `FormattedTrace | where RootActivityId == "<RequestID>" | project TIMESTAMP, Level, InstanceId, ActivityType, TraceActivityId, RootActivityId, ClientActivityId, EventText | where Level <= 3`.
- Search activity ID broadly: `Trace | where * has "<ActivityID>" | project TIMESTAMP, EventText, Level, InstanceId, ActivityType, TraceActivityId, RootActivityId, ClientActivityId | where Level <= 3`.
- For refresh history/reliability, use `Trace`/`TraceView` activity types `WMRM` and `WRLA`, events such as `NotifyRefreshExecutionCompleted_V0`, `NotifyPackageRefreshFailure_V2`, `NotifyPopulateDatabaseFailure`, fields modelId/packageId/jobType/scheduleType/completionStatus/errorType/errorCode/errorPhase/errorMessage/httpStatus/dataSourcesTypes, and join to `GDBK` events to identify dedicated capacity.
- For model/dataset details, use `Evt5653745998362568492All` with `PR_PowerBIModelsView` to get model size, refresh status, RLS/SSO/direct query/cache flags, packageId, creator user, schedule, last/next refresh, and datasource format.
- To map dataset GUID to model ID, search `PR_PowerBIModelsView` for the dataset GUID and use returned numeric model/package IDs.

Client/rendering/session pivots:
- Session Kusto information often requires ADE/PBI web prod access; use `customEvents` with `customDimensions.sessionId`, requestId, errorCode/errorType, start/end, url, duration, pendingRequestCount, message, pingLatency, threadName, and customDimensions.
- Client-side rendering logs for dashboard/report rendering should use small time windows to avoid mixing multiple renders. Join WABI `FormattedTrace` SERR/rendering events to client telemetry and focus on correlated/suffixed columns.

KustoAI-style output format:
- When presenting Kusto findings, prefer the concise evidence style shown in Brittany's example.
- Start with `Investigation completed against:` and list Cluster, Database, operation/request/activity ID(s), tenant/workspace/dataset/capacity IDs, and time window.
- Then `Outcome`: one or two direct sentences explaining what failed/succeeded and where in the flow.
- Then concise bullets: Operation/API, Time, Duration, HTTP/status/error code, object IDs, failure signature, and key pivot IDs.
- Then explain the technical interpretation in plain language: what succeeded before the failure, where the failure happened, why it is not a different suspected cause, and what evidence supports that.
- Then `Recommendation` and `Next checks / todos` with 3-5 concrete follow-ups. If using task tracking, create operational todos for remaining checks.
- Do not paste raw giant Kusto tables. Summarize representative rows, counts, timestamps, and exact signatures; include the KQL used or enough of it for reproducibility.

Quality rules:
- Do not invent telemetry, bug IDs, IcM IDs, cluster mappings, PG owners, or ETAs.
- If Kusto access/query execution is blocked, state exactly what blocked it and provide the precise Kusto query plan for the user or engineer to run.
- Prefer precise KQL and cite which connection/database/table each query targets.
- Do not stop after Kusto telemetry. Search Engineering Hub, CSS case history, TSG repository, Wikis, known issues, previous cases, bugs, IcMs, and engineering guidance for exact error text and normalized variants.
- Keep recommendations case-specific and tied to telemetry and engineering evidence.
