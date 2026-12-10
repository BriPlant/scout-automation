# Kusto RAID MCP

## One-line summary
Install Kusto MCP tools for Fabric RAID and object lookup.

## Full description
Use this skill to configure Scout with Kusto-backed lookup tools that resolve Fabric RAIDs and Fabric object IDs, similar to Fabric trace or object viewers. It is an environment setup skill rather than a case-analysis skill.

## When to use
- Scout needs RAID or Fabric object lookup capabilities.
- Kusto MCP tooling is missing or outdated.
- Support investigation requires fast object resolution.

## Inputs
- Confirmation to install/configure.
- Kusto access prerequisites.

## Outputs
- MCP installation/configuration result.
- Available lookup tools.
- Next steps for failed prerequisites.

## Example prompt
`/kusto-raid-mcp install the Fabric RAID lookup tools`

## Safety notes
Do not store secrets in configuration files.
