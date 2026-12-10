# Kusto RAID MCP

## One-line summary
Install and verify Kusto MCP lookup tooling for Fabric RAID and object diagnostics in Scout.

## Full description
Use this skill to set up and validate the Kusto-backed MCP capability used for Fabric support diagnostics (RAID/root activity lookup, object lookup, schema/table exploration, and direct query execution). This is an environment enablement skill, not a case triage skill.

It prepares the local Scout environment so case workflows can quickly resolve activity traces and object metadata without manual cluster hunting.

## When to use
- RAID lookup tools are missing from the current Scout environment.
- Kusto MCP tools exist but are outdated or misconfigured.
- A support workflow requires Fabric trace/object resolution and the tools are unavailable.

## Required inputs
- Confirmation to install or repair the Kusto MCP setup.
- Valid access prerequisites (AAD account and Kusto access as required by your org).
- Optional preferred defaults (clusters/databases used most often).

## Guardrails (non-negotiable)
- Never store secrets, tokens, or credentials in repository files.
- Never commit machine-specific secrets to git.
- Never report success until tool discovery and basic probe calls succeed.
- Never modify unrelated MCP servers or global settings beyond what is required.

## Setup flow
1. **Preflight**
   - Confirm current Scout version and tool availability.
   - Detect whether Kusto MCP tools are already registered.

2. **Install or repair**
   - Install or reconfigure the Kusto MCP package/registration.
   - Ensure expected commands are exposed (query, table/schema listing, RAID/object lookup).

3. **Configure endpoints**
   - Validate cluster URL format and database names.
   - Save only non-secret configuration required for operation.

4. **Connectivity validation**
   - Run a lightweight read probe (list tables or equivalent safe query).
   - Validate lookup endpoints return structured results.

5. **Operational smoke tests**
   - Exercise at least one RAID lookup and one object lookup path.
   - Confirm output shape is consumable by downstream skills.

6. **Report final status**
   - Provide success/failure, what changed, and exact next action if blocked.

## Output contract
- Installation status: `installed | repaired | already-ready | blocked`
- Registered tool set (what is available after setup)
- Validation results for:
  - query execution
  - table/schema discovery
  - RAID lookup
  - object lookup
- Blockers and remediation steps (if any)

## Troubleshooting expectations
- If authentication fails: report auth failure clearly and stop.
- If cluster access fails: return cluster/database + failing operation, do not mask errors.
- If partial setup succeeds: mark status `blocked` (not success) until full validation passes.

## Example prompts
- `/kusto-raid-mcp install the Fabric RAID lookup tools`
- `/kusto-raid-mcp repair my Kusto MCP setup and verify RAID + object lookup`

## Safety notes
This skill configures diagnostic infrastructure. Keep configuration minimal, non-secret, and auditable.
